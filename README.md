# VocalPlus-Releases
Automatic releases and updates for YARG Vocal+

## Current test release: v2.2.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.2.0.zip).

Existing v1.8+ installations automatically upgrade through the epoch-2 feed. For this bootstrap to v2.2, leave YARG and the official YARC Launcher closed as required by the previous updater. Fresh installations: extract the full ZIP and run Setup.cmd once.

### v2.2 live update and launch admission

- Subsequent signed protocol-1 releases with unchanged critical gate files can install while YARC is open, provided its selected Nightly profile is bound and its gate, binary receipts, and adapter are healthy.
- Launch Nightly coordinates with the same exclusive updater admission lock. An existing update finishes before the launch proceeds; the gate holds admission through final recovery and YARG process creation.
- The durable pending receipt prevents launching a partially applied live update. Temporary Nightly readiness problems retry; a failed eligible update blocks launch instead of claiming success.
- Gate migrations, changed gate files or unsupported bindings remain closed-launcher operations. Running YARG is never deliberately modified or terminated.
- v2.1 launcher-open checks and v2.0 completion notifications remain. Gameplay and compatibility baseline are unchanged.

Offline concurrent-process lock/commit tests, signed package and HTTPS tests, notification/trigger policies and launch-gate/recovery regression models passed. Windows policy fixtures are included in setup. Actual Windows/YARC live-update and launch behavior remains to be confirmed.

## Current release feed (v1.8+)

[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains a base64-encoded signed ZIP. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains its decoded SHA-256. Clients verify the pinned signature and all file hashes. Only v1.8+ can authenticate this feed with the epoch-2 key; the old feed remains unchanged.

Previous versions:
* [v2.1.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.1.0.zip) — launcher-open update check.
* [v2.0.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.0.0.zip) — verified update notification.
* [v1.9.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip) — Hybrid visual repair.
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — first-install path fix and one-time trust bootstrap.
* [v1.7.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.7.0.zip), old feed: [latest.zip.b64](latest.zip.b64)
* [v1.6.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.6.0.zip)
