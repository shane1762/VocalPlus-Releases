# VocalPlus-Releases

Automatic signed releases and updates for YARG Vocal+.

## Current test release: v2.4.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.4.0.zip).

Existing v2.3 installations are eligible for this update while the official YARC Launcher is open, YARG is idle, and the gate is healthy. Earlier versions may need both applications closed for the initial upgrade. New installations: extract the full ZIP and run Setup.cmd once.

### v2.4 native adapter upgrades

- The existing launcher-facing VocalPlusGate.exe is a permanent version-independent bootstrap; cached launch path and native request protocol are unchanged.
- The separate signed native adapter source is compiled before taking maintenance and launch locks. The updater stops only its own verified adapter and supervisor, publishes the binary and receipt, and starts the new adapter at the same loopback endpoint.
- The updater checks the new process identity and health, retries transient socket binding failures, and attempts rollback if replacement fails. A durable pending journal blocks premature game launch and allows signed recovery.
- YARC and YARG executables are never patched or deliberately stopped. The local adapter may briefly be unavailable during replacement; actual launcher retry behavior is unverified.
- The stable bootstrap, incompatible protocol migrations and trust-key changes remain outside this live replacement contract.
- 182 offline regression checks passed, including actual local process/socket replacement and rollback models, signed archive verification and local HTTPS delivery. A real Windows executable replacement/rollback fixture is included and runs on a native upgrade. Windows/YARC end-to-end behavior has not been executed in the development environment.

## Current release feed (v1.8+)

[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) is the signed ZIP in base64. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains the decoded SHA-256. Existing epoch-2 signing key and legacy feed unchanged.

Previous releases:
* [v2.3.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.3.0.zip) — live gate policy upgrades.
* [v2.2.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.2.0.zip) — open-launcher signed updates.
* [v2.1.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.1.0.zip) — launcher-open update checks.
* [v2.0.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.0.0.zip) — update notifications.
* [v1.9.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip) — Hybrid visual repair.
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — trust bootstrap.
