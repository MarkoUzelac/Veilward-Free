# Veilward

<p align="center">
  <img src="assets/veilward-social-card.svg" width="100%" alt="Veilward — Android privacy and security suite">
</p>

<p align="center">
  <strong>Defensive Android privacy app · Free 1.1.0 · versionCode 2</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/release-1.1.0%20built%20and%20signed-2ea44f" alt="Release 1.1.0 built and signed">
  <img src="https://img.shields.io/badge/public%20APK%20download-not%20yet%20mirrored%20here-lightgrey" alt="Public APK download not yet mirrored here">
  <img src="https://img.shields.io/badge/source-private-7c3aed" alt="Source code private">
  <img src="https://img.shields.io/badge/Android-minSdk%2026%20%7C%20targetSdk%2035-3DDC84?logo=android&logoColor=white" alt="Android 8 minimum">
  <img src="https://img.shields.io/badge/distribution-binary%20only-7c3aed" alt="Binary-only distribution">
</p>

## Release status

Veilward Free **1.1.0** (versionCode 2) is built and signed. The release contains:

| File | What it is | Size | SHA-256 |
|---|---|---|---|
| `veilward-1.1.0.apk` | **Standard** build, minimal permissions (recommended) | 725,252 bytes | `090c1f20a1d2dd2630db6afb3f73d2f6cf7628a86c27d277cdd6c89f8a7de719` |
| `veilward-1.1.0-smsguard.apk` | Separate sideload-only build that also reads incoming SMS to warn about dangerous links | 727,280 bytes | `43ab5f0511ea7773af46323ec66735b1d0571dd95a38c4b9450df4336ae1c3e4` |
| `SHA256SUMS.txt` | Checksums of the release files | 179 bytes | `81d84ec84770747287b458a70730b28eb581e75c5854e13c915e775cdc5b55ab` |
| `SIGNING-CERTS.txt` | Signing-certificate information | 675 bytes | `55b9c467eadbc83b9dcc4cda41ac41f52dbb0170a63fb5deae83cb3bd0fb8b2b` |

**Public download from this repository is not available yet.** The release files are held in the private source repository, and they have not been copied into this public repository, so there is no download link here. Do not install APKs offered by third parties, pull-request artifacts, or debug-signed builds. Status page: [`downloads/`](downloads/).

### About version 1.1.0

Rebrand to Veilward. Same app and the same `applicationId` (`com.markouzelac.privacyhardening`), so existing installs can update. New icon (dark background, phosphor-green shield), updated name in the interface.

- **Android minimum:** API 26 / Android 8.0, targets API 35
- **Source repository:** private
- **Public repository:** binary-only distribution information

## About

Veilward is a defensive Android privacy and security application. It focuses on local DNS filtering, threat-feed monitoring, app permission and tracker inspection, link checking, guided privacy settings, and MVT-compatible exports.

### Important limitations

- Veilward does **not** guarantee protection against Pegasus, Predator, zero-click exploits, or other advanced spyware.
- It cannot patch the Android OS or control another app's WebView or background behavior.
- DNS filtering does not cover hard-coded IP addresses, DNS-over-HTTPS, or custom Private DNS bypasses.
- Static scanner and emulator results do not replace independent review or physical-device testing.

If you believe a device may already be compromised, contact a trusted digital-security helpline or an independent forensic expert. Do not rely on this app as the sole protective measure.

## Verification

See [VERIFICATION.md](VERIFICATION.md) before installing an APK. A valid release must include matching SHA-256 hashes and a stable signer certificate fingerprint.

## Privacy and copyright

Application source code and compiled application binaries are proprietary. Copyright © 2026 Marko Uzelac. All rights reserved. See [LICENSE](LICENSE).

Third-party datasets, libraries, trademarks, and indicators retain their own licenses. No permission is granted to copy, modify, redistribute, sublicense, reverse engineer, or publish this project's binaries or source except where required by applicable law or expressly authorized in writing.

## Security reporting

See [SECURITY.md](SECURITY.md). Do not publish private signing keys, API tokens, keystores, or private customer data in an issue or pull request.

---

# Hrvatski

## O Veilwardu

Veilward je obrambena Android aplikacija za privatnost i sigurnost: lokalni DNS blokator, feedovi prijetnji, provjera aplikacija i dopuštenja, provjera poveznica i vođena kontrolna lista postavki.

**Verzija 1.1.0 je izgrađena i potpisana**, a kontrolni zbrojevi SHA-256 navedeni su gore. **Javno preuzimanje iz ovog repozitorija još nije dostupno**, jer datoteke izdanja još nisu prenesene ovamo. Izvorni kod ostaje privatan.

Ako sumnjate na napredan spyware ili već kompromitirani uređaj, obratite se neovisnom stručnjaku za digitalnu sigurnost. Ova aplikacija ne jamči zaustavljanje zero-click napada.
