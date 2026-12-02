# Troubleshooting

## CUPS says printer credentials are invalid

1. Inspect `lpstat -t`, the queue's IPPS URI, and the test output from `scripts/verify-endpoint`. Check that the exact host or address appears in the certificate SAN, the printer clock is correct, and the expected issuer and leaf are served on both ports. Server certificate credentials can be the issue even when the message looks like a password error.
2. If OpenSSL passes but CUPS fails, check the installed trust file, directory traversal permissions, per-user overrides, and any SELinux or AppArmor denials. Use `sudo namei -l /etc/cups/ssl/site.crt` to inspect access. The interactive client and the backend can see different files or cached certificates. Record and compare fingerprints before changing any cache entry. Preserve distro directory permissions and keep strict settings active.
3. Once trust is corrected, enable the paused queue with `sudo cupsenable Studio_Printer`. Check existing jobs first to avoid duplicate output. Run one plain-text test and confirm physical output.

For a short diagnostic window, record the previous debug setting from `sudo cupsctl`, then run:

```bash
sudo cupsctl --debug-logging
sudo journalctl -u cups.service -n 150 --no-pager
sudo cupsctl --no-debug-logging
```

Use the configured `ErrorLog` destination if your release writes logs elsewhere. Restore the earlier debug setting if it was already enabled. Sanitize logs before sharing.

## LLMNR reports a permission error

A runtime link change requires authorization over the resolver D-Bus interface. Shell redirection also runs with the shell's privileges, so prefixing the command with `sudo` does not elevate a following `>`. Check whether the resolver is active and confirm which service owns the link before editing settings.

```bash
systemctl is-active systemd-resolved
resolvectl status
nmcli connection show --active   # When NetworkManager manages the link
```

On a systemd-resolved host, replace `LINK` with an actual interface and try `sudo resolvectl llmnr LINK no` for a runtime diagnostic. If elevated access still fails, inspect `sudo journalctl -u systemd-resolved` and local authorization policy. For persistence, create the drop-in directory with `sudo install -d /etc/systemd/resolved.conf.d` and use `sudoedit /etc/systemd/resolved.conf.d/60-printing-llmnr.conf`. Choose a new file or back up any existing one.

```ini
[Resolve]
LLMNR=no
```

Restart with `sudo systemctl restart systemd-resolved`. Check `resolvectl status` and confirm the printer still resolves through unicast DNS with `getent ahosts printer.example.test`. If managing individual links through NetworkManager with a compatible DNS plugin, record the old value using `nmcli -g connection.llmnr connection show PROFILE`, then use `sudo nmcli connection modify PROFILE connection.llmnr no`. Reapply the link or reconnect from a local console, and verify the active setting. Restore the saved profile value or remove only your new resolver drop-in to roll back. Restart or reconnect and verify again.

On hosts without systemd-resolved, check the resolver's own documentation and whether any service listens on port 5355. LLMNR and mDNS have separate settings. This runbook uses explicit DNS or IP addressing. [systemd resolver settings](https://www.freedesktop.org/software/systemd/man/latest/resolved.conf.html) · [NetworkManager profile settings](https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nm-settings-dbus.html)
