# Security

## Supported release boundary

Only releases that have passed signature, checksum, security scan, emulator, and physical-device checks should be considered for publication.

## Reporting a vulnerability

Send security reports privately to the repository owner; do not publish signing keys, private files, exploit payloads, or personal information. Include:

- affected component and version;
- reproducible steps or a minimal proof of concept;
- environment details;
- suggested remediation when available.

## Distribution boundaries

- Application source remains private.
- No keystore, signing credential, API key, CI secret, or Cloudflare tunnel token is stored here.
- Official binaries are limited to the binary-only release manifest and verification files.
- Pull-request artifacts and debug-signed APKs must never be described as production releases.

No static-analysis or emulator result is a guarantee of safety.
