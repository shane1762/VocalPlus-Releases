# VocalPlus-Releases
Automatic releases and updates for YARG Vocal+

## Current test release: v2.0.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.0.0.zip).

Existing v1.8+ installations automatically upgrade through the epoch-2 feed when YARG and the official YARC Launcher are closed. Fresh installations: extract the full ZIP and run Setup.cmd once. The signing key and gameplay compatibility baseline are unchanged.

### v2.0 verified update notifications

- A verified upgrade requests a native Windows desktop notification: **Vocal+ updated** / Version X.Y.Z is installed and verified. Launch YARG normally.
- The notification is dispatched by the incoming setup, including the first upgrade from v1.8 or v1.9. No manual setup is required.
- Detached notification process, durable completion receipt, exclusive worker lock, duplicate suppression, and bounded retries. Normal Windows notification and Focus settings are respected.
- Notification status is included in diagnostics. A shell notification failure never changes installation success.
- The v1.9 gameplay plugin and existing Nightly launch gate are unchanged.

Offline policy, release signatures, HTTPS delivery, update/rollback, and launch-gate regression models passed. Windows policy fixture tests are included in setup. Actual Windows desktop notification appearance remains to be confirmed.

## Current release feed (v1.8+)

[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains a base64-encoded signed ZIP. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains its decoded SHA-256. The installed client checks the pinned signature and all file hashes. Only v1.8+ can authenticate this feed with the epoch-2 key; the old feed remains unchanged.

Previous versions:
* [v1.9.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip) — Hybrid visual repair.
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — first-install path fix and one-time trust bootstrap.
* [v1.7.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.7.0.zip), old feed: [latest.zip.b64](latest.zip.b64)
* [v1.6.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.6.0.zip)
