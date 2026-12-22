# VocalPlus-Releases
Automatic signed releases and updates for YARG Vocal+.

## Current test release: v2.3.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.3.0.zip).

Existing v2.2 installations are eligible to upgrade with the official YARC Launcher open, while YARG is idle and the gate is healthy. Earlier epoch-2 installations can update automatically when both close. Fresh installation: extract the ZIP and run Setup.cmd once.

### v2.3 live gate policy updates
- Compatible signed gate policy scripts can update behind the unchanged cached launcher executable and loopback adapter.
- A changed resident supervisor is restarted only after its exact process identity is verified. The pending journal and launch admission lock prevent premature game launch, and fresh supervisor health is required before commit.
- An in-progress gate invocation can finish with its already-loaded policy; the next invocation uses the new policy. No deliberate termination of YARC or YARG.
- Native transport, trust-anchor or incompatible protocol changes still require a closed-launcher migration.
- Offline signed package, HTTPS, launch admission, recovery, notification and gate contract regression checks passed. Actual live Windows/YARC behavior remains to be verified.

## Current release feed (v1.8+)
[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains the signed ZIP in base64. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains its decoded SHA-256. Existing epoch-2 signing key and legacy feed unchanged.

Previous versions:
* [v2.2.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.2.0.zip) — open-launcher signed updates.
* [v2.1.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.1.0.zip) — launcher-open update check.
* [v2.0.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.0.0.zip) — verified update notification.
* [v1.9.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip) — Hybrid visual repair.
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — first-install path fix and trust bootstrap.
