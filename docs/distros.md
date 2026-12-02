# Distribution setup

Commands assume a systemd host with CUPS 2.4 and OpenSSL 3. Install packages from your distro repositories. Record package versions and whether CUPS reads the site CA before declaring a port validated. Run these checks after starting the service.

```bash
cups-config --version   # If the development tools are installed
openssl version
command -v lpadmin lpstat ipptool flock timeout
systemctl status cups.service
test -S /run/cups/cups.sock
```

If the socket differs, check the active `Listen` directive and use the matching local socket with the manual commands in the CUPS guide. Check that the distro ships the named IPP test in `/usr/share/cups/ipptool/`.

## Fedora

Reference deployment. These package commands and the driverless script are a reconstruction.

```bash
sudo dnf install cups cups-client cups-ipptool openssl
sudo systemctl enable --now cups.service
rpm -q cups cups-client cups-ipptool
```

Keep SELinux enforcing. Use `restorecon` on changed CUPS files. Review `journalctl -u cups.service` for scheduler and backend messages.

## Debian

Untested end-to-end. Use a release with OpenSSL 3.

```bash
sudo apt update
sudo apt install cups cups-client cups-ipp-utils openssl
sudo systemctl enable --now cups.service
dpkg-query -W cups cups-client cups-ipp-utils
```

## Ubuntu

Untested end-to-end. Use a release with OpenSSL 3. Review journal and AppArmor messages before changing file access.

```bash
sudo apt update
sudo apt install cups cups-client cups-ipp-utils openssl
sudo systemctl enable --now cups.service
dpkg-query -W cups cups-client cups-ipp-utils
```

## Arch Linux

Untested end-to-end. Update according to Arch's full-upgrade procedure.

```bash
sudo pacman -Syu cups openssl
sudo systemctl enable --now cups.service
pacman -Q cups
```

## openSUSE

Untested end-to-end. Check the provider for your Leap or Tumbleweed release.

```bash
sudo zypper install cups cups-client openssl
zypper search --provides /usr/bin/ipptool
sudo systemctl enable --now cups.service
rpm -q cups cups-client
```

Install the provider reported by Zypper if `ipptool` is absent. Check the journal and AppArmor logs for access failures.

Return to the [common setup](../README.md#repeat-the-deployment). Package references are available from [Fedora](https://packages.fedoraproject.org/pkgs/cups/cups-ipptool/), [Debian](https://packages.debian.org/search?keywords=cups-ipp-utils), and [Arch](https://archlinux.org/packages/extra/x86_64/cups/files/).
