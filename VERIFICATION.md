# Veilward APK verification

This repository does not publish source code or unreleased artifacts.

## Release availability

No production APK is currently published. A build is not production-ready merely because it exists in CI or an emulator can launch it.

An official production release must provide:

1. an exact release version and source commit;
2. the Standard and SMS Guard APKs;
3. SHA-256 checksums;
4. signer certificate SHA-256 fingerprints for both APKs;
5. completed ClamAV and MobSF reports;
6. Google Play Services emulator evidence;
7. successful physical-device install and upgrade tests;
8. owner approval of the exact artifact hashes.

## Verify SHA-256

Linux or macOS:

```bash
sha256sum -c SHA256SUMS.txt
```

Windows PowerShell:

```powershell
Get-FileHash .\Veilward.apk -Algorithm SHA256
```

The calculated hash must match `SHA256SUMS.txt` exactly. A matching hash proves integrity only, not that the APK is malware-free or suitable for every device.

## Verify the signer

```bash
apksigner verify --verbose --print-certs Veilward.apk
```

Compare the certificate SHA-256 digest with the exact fingerprint published for that release. The production signer must remain stable for upgrades.

## Verification report limitations

- ClamAV checks signatures; a clean result does not prove absence of malware.
- MobSF findings are heuristic static-analysis results, not certifications.
- Emulator testing does not replace a physical-device QA report.
- Zero VirusTotal detections are meaningful only when a timestamped report exists for the exact APK hash.

Do not install debug-signed, CI-preview, or otherwise unapproved APKs as production releases.
