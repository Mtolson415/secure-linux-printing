# Dedicated P-521 printer CA and PKCS#12

Run on a trusted signing machine with protected storage. Choose new output directories on an encrypted volume outside the checkout. OpenSSL prompts for key passphrases and the PKCS#12 export password. Use a strong, unique export password supported by the firmware. Keep the CA key offline after issuance and distribute only the CA certificate to clients.

```bash
scripts/pki root /secure/offline/printing-ca
scripts/pki issue /secure/offline/printing-ca /secure/transfer/printer dns printer.example.test
# For a fixed address, use: ip 192.0.2.10
```

The root is a P-521 ECDSA signing CA with a five-year validity and a path length of zero. The one-year P-521 server certificate has a DNS or IP SAN and the TLS server EKU. The PKCS#12 bundle contains the leaf, its private key, and the CA certificate. The script verifies the issued certificate and reopens the bundle to check its integrity. Record the public root fingerprint and verify it over a separate trusted path before installing the CA.

Before changing the printer, record the active TLS certificate selection and fingerprint, keep any supported backup, and make sure you have local access for recovery. In Epson Web Config, look under **Network Security → SSL/TLS → Certificate**. Import **Certificate with Private Key (PKCS#12)**, enter the export password, and activate the CA-signed certificate if the firmware presents a separate selector. Use an authenticated management connection. Confirm menu labels and import support on your firmware. [Epson Web Config reference](https://download4.epson.biz/sec_pubs/bs/pdf/WebConfig_rg_en_RevB.pdf#page=64)

Verify the new leaf on HTTPS (typically TCP 443) and IPPS (typically TCP 631). Check chain, name and leaf fingerprint against the certificate you issued. Repeat after firmware changes. If import fails, check the printer clock, curve support, password restrictions and bundle format. Keep the previous certificate selection available until verification is complete.

```bash
openssl x509 -in /secure/transfer/printer/printer.crt -noout -fingerprint -sha256 -dates
openssl s_client -connect printer.example.test:443 -servername printer.example.test \
  -CAfile /secure/offline/printing-ca/root.crt -no-CApath -no-CAstore \
  -verify_hostname printer.example.test -verify_return_error -brief </dev/null
```

Remove transfer copies of the bundle after import. Retain any required recovery copy in protected storage. For rollback, select the previous known-good certificate using local management access, restore the matching client trust configuration, and re-run TLS and print validation. For a compromised printer key, reissue immediately and apply revocation only where verified to be enforced. If enforcement is unavailable, replace and retire the dedicated CA trust as part of recovery. For a compromised CA key, replace both root and leaf and remove the old root from every client.
