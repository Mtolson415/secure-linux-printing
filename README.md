# Secure Linux Printing

Configure CUPS to verify a network printer’s identity before sending a job over IPPS. The reference deployment printed a physical page from Fedora to an Epson EcoTank ET-8500.

```mermaid
flowchart LR
  A[Local application] --> B[Unshared CUPS queue]
  B -->|IPPS with certificate verification| C[Epson ET-8500]
```

The Linux host spools jobs and initiates the connection. LAN sharing and remote printing are separate deployment stages.

[Case study](docs/case-study.md) · [Repeat the deployment](#repeat-the-deployment) · [Troubleshooting](docs/troubleshooting.md)

## Deployment record

| Scope | Evidence |
| --- | --- |
| Fedora and ET-8500 | TLS verification, successful IPP attribute query, and physical print confirmed in the reference deployment |
| Scripts in this repository | Exercise against a lab target before applying to a working print server |
| Debian, Ubuntu, Arch, and openSUSE | Porting guides. Physical print and backend trust behavior remain untested |
| Network scanning, mobile print, remote print | Untested end-to-end. The Fedora deployment reached the eSCL capabilities endpoint over validated HTTPS |

## Repeat the deployment

1. Install dependencies using the [distro guides](docs/distros.md). Reserve the printer address or provision local DNS. Use the same identity in the certificate SAN and queue URI.
2. Generate and import the printer certificate using the [dedicated P-521 CA workflow](docs/pki.md).
3. Follow [CUPS trust and queue setup](docs/cups.md) for validation, rollback, and a physical test print.
4. Use [troubleshooting](docs/troubleshooting.md) for resolver permissions, certificate errors, and scheduler logs.

See the [sanitized Fedora case study](docs/case-study.md) and the [untested roadmap](docs/roadmap.md). Addresses and names in examples are placeholders. Keep private keys, bundles, passwords, exported settings, job files, and raw logs outside the repository.

Licensed under the [MIT License](LICENSE).

---

[Michael Tolson](https://github.com/Mtolson415) · [Portfolio](https://miketolson.com/)
