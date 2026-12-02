# Strict CUPS trust and queue setup

This runbook targets a standalone local CUPS scheduler using CUPS 2.4. Schedule a maintenance window if the scheduler already serves queues. Site trust and client policy can affect every local destination. Read the installed `client.conf(5)` and the [OpenPrinting encryption guide](https://openprinting.github.io/cups/doc/encryption.html) for your release.

1. Make a restricted backup directory with `sudo mktemp -d /root/printing-backup.XXXXXXXX`. Record its path. For each existing file, use `sudo cp -a` to back up `/etc/cups/client.conf` and `/etc/cups/ssl/site.crt` into that directory. Record any originally absent file. Compare an existing site CA before proceeding. If other queues depend on it, evaluate the release's trust-store behavior on a dedicated host before changing it.
2. Verify the root certificate's SHA-256 fingerprint. Install only the public root at `/etc/cups/ssl/site.crt` with `sudo install -o root -g root -m 0644 /secure/transfer/printing-root.crt /etc/cups/ssl/site.crt`. Use the existing directory and its distro permissions. If missing, check the package's expected directory and security labels before creating it. On SELinux systems run `sudo restorecon -v /etc/cups/ssl/site.crt`.
3. Use `sudoedit /etc/cups/client.conf`. Preserve unrelated directives and set each of these exactly once. Review per-user `~/.cups/client.conf` and the actual scheduler and backend environments for overrides.

```conf
TrustOnFirstUse No
AllowAnyRoot No
AllowExpiredCerts No
ValidateCerts Yes
DigestOptions DenyMD5
```

4. Run `sudo cupsd -t` to check scheduler configuration and then `sudo systemctl restart cups.service`. The scheduler check alone cannot establish how libcups applied client trust. Check both explicit OpenSSL validation and the IPP query from your ordinary user session. If those differ, see [troubleshooting](troubleshooting.md).

```bash
scripts/verify-endpoint /secure/transfer/printing-root.crt dns printer.example.test 631 /ipp/print
sudo scripts/cups-queue add Studio_Printer ipps://printer.example.test:631/ipp/print
printf 'Secure printing validation\n' | lp -d Studio_Printer
lpstat -p Studio_Printer
lpstat -W completed -o Studio_Printer
```

Use the exact IPP resource the printer advertises. The script uses driverless IPP Everywhere. If the model fails on your firmware, use a supported driver per the distro while retaining the validated IPPS device URI. A queue submission only proves spooling. Check the printed page and scheduler logs. Perform a negative certificate test on an isolated equivalent endpoint with a wrong SAN or an untrusted CA. Require both the OpenSSL check and CUPS query to reject it, then test the scheduler backend in the same isolated environment without modifying production trust.

## Rollback

Remove only a queue created for this deployment after checking that its jobs are drained. The add script rejects pre-existing queues and tries to remove a partial creation on failure. Serialize administrative work on this queue while deploying or removing it.

```bash
sudo scripts/cups-queue remove Studio_Printer
```

Restore backed-up CUPS files using `sudo cp -a` and remove each deployment file only if it was originally absent. Reapply distro security labels as appropriate. Check `sudo cupsd -t`, restart CUPS, and verify the previous queues and service state. If manually rolling back a custom socket setup, use `sudo lpadmin -h /path/to/cups.sock -x Studio_Printer` after draining the queue. Restore the printer certificate separately if it was changed. Restore the original service enablement only if the deployment changed it and the service has no other users.
