# VocalPlus-Releases
Automatic releases and updates for YARG Vocal+

## Current test release: v1.7.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.7.0.zip).

Extract the complete ZIP and run Setup.cmd once on Windows. Read the included README and setup confirmation before proceeding. Launch Nightly using the official YARC Launcher afterwards. Vocal+ checks for signed upgrades in the background and applies a newer valid release when YARG and YARC are closed.

### v1.7 changes
* Checks the feed every 30 minutes after success; retries failures after five minutes.
* Handles HTTP 304, cache drift, stale feeds, same-version content conflicts, and crowded download folders.
* Honors feed opt-out for cached remote candidates. Rechecks installed version under the setup lock to avoid concurrent downgrade; defers on transient lock contention.
* Current reference: official Nightly b4522 and YARC Launcher v1.3.0. No gameplay or gate-protocol changes.

## Release feed

The stable HTTPS endpoint is [latest.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest.zip.b64). It contains a base64-encoded signed ZIP. The client verifies the pinned RSA signature and exact file hashes before accepting an upgrade; [latest.sha256.txt](latest.sha256.txt) is provided for independent download verification. Releases are immutable by version; do not replace signed bytes without incrementing the version. The private signing key is not published.

The v1.6 hosted payload was fetched and verified before building v1.7. v1.7 passed independent signature, real local HTTPS, cache, update-selection, and recovery models. Official launcher source comparison and existing b4522 managed runtime/signature checks passed. Windows PowerShell, actual Unity gameplay and real official-launcher/Nightly updates have not been validated end to end. Experimental software; unknown or incompatible changes fail closed where the gate remains bound.

Previous installer: [v1.6.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.6.0.zip).
