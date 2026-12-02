# Roadmap · untested end-to-end

## Network scanning over eSCL

The Fedora case reached ScannerCapabilities over validated HTTPS. Confirm the actual eSCL path and port in Web Config or the printer's service records. Start with a targeted request against your printer and confirm an XML capability response.

```bash
curl --fail --show-error --cacert /secure/transfer/printing-root.crt \
  https://printer.example.test/eSCL/ScannerCapabilities
```

Next, evaluate sane-airscan on each distro. Confirm that the installed client validates the printer certificate using its supported trust store and that its eSCL session remains over HTTPS. Test one page with both a valid certificate and an isolated invalid-certificate case. Record the app, distro, firmware, and observed transport. Revert any test entries from the scanner configuration and remove any additional CA installed solely for the experiment. [sane-airscan upstream](https://github.com/alexpevzner/sane-airscan)

## Mobile LAN printing

Test AirPrint and Mopria separately. Determine whether each client can use a validated direct IPPS connection or requires a shared CUPS queue and discovery. Test DNS-SD on an isolated LAN, establish compatible certificate trust on the client, and verify the selected job destination and transport on both legs. Scope any advertised service and firewall rules to authorized networks. Accept only after a physical test and a negative trust check. Remove experimental sharing and discovery entries on rollback.

## Remote printing

Prototype access over a VPN to a dedicated gateway queue. Validate a certificate for the gateway name and verify the gateway-to-printer IPPS connection independently. Require authenticated submission, least-privilege firewall rules and restricted queue administration. Keep printer IPP and Web Config off the public internet. Validate an authorized user's physical output and rejection of an unauthorized user before wider rollout. Document how to revoke client access, disable sharing, and remove the VPN route and firewall rules.
