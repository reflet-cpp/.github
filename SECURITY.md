# Security policy

## Reporting a vulnerability

Do not open a public issue for security vulnerabilities.

Report vulnerabilities privately through GitHub's **Private Vulnerability Reporting** (under the repository **Security** tab → **Report a vulnerability**). Include:

- Affected repository and commit or tag
- Steps to reproduce or a minimal proof of concept
- Impact assessment (memory safety, OTA signature bypass, privilege escalation, or denial of service)

Maintainer review is handled by `@WeekAhrin`. You will receive an acknowledgement as soon as the report is triaged.

## Supported versions

Security fixes are applied to the `main` branch and latest tagged release of each active repository.

## OTA signing

Production `.fpak` and `.rpatch` bundles should use asymmetric RFC 8032 Ed25519 signing (`reflet patch keygen` + `--ed25519-key` + `OtaClientConfig::verify_ed25519_pubkey`). Keep private signing seeds out of repositories and client binaries; store them in protected CI secrets or offline storage.
