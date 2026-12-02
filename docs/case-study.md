# Case study · Epson EcoTank ET-8500 on Fedora

A Fedora host ran CUPS and sent print jobs to an ET-8500 over a LAN. The printer address, system details, usernames, certificate subject and job IDs are omitted. The examples elsewhere use reserved DNS and IP values.

- The printer served a certificate issued by a dedicated CA. An OpenSSL check of the IPPS endpoint on TCP 631 validated the chain and IP identity. The captured handshake negotiated TLS 1.2, ECDSA P-521 authentication, P-521 ephemeral ECDH and AES-256-GCM. This was classical cryptography.
- The captured CUPS configuration disabled trust on first use, arbitrary roots, and expired certificates, and enabled certificate validation. The direct Get-Printer-Attributes test passed. The scheduler showed the IPPS queue accepting requests while disabled and reporting a credentials error.
- After the queue was re-enabled, a new plain-text job was submitted and the operator confirmed it printed. The available logs do not establish the root cause of the earlier credentials failure. The record also leaves the final installation state of the dedicated CUPS CA file unconfirmed.
- The eSCL capabilities endpoint was reached over verified HTTPS. A scanner application, mobile clients, and remote clients remained outside the completed print test.

The reusable driverless workflow is a reconstruction. The observed result demonstrates the Fedora host-to-printer leg, with client-to-server sharing a separate test.
