# VocalPlus-Releases
Automatic releases and updates for YARG Vocal+

## Current test release: v2.1.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.1.0.zip).

Existing v1.8+ installations automatically upgrade through the epoch-2 feed when YARG and the official YARC Launcher are closed. Fresh installations: extract the full ZIP and run Setup.cmd once. The release signing key and gameplay compatibility baseline are unchanged.

### v2.1 launcher-open update check

- The existing watcher observes official launcher process startup and detectable window reopen from the tray. A launcher-open event immediately revalidates the signed feed, bypassing the 30-minute local polling throttle, while retaining conditional HTTPS requests.
- Busy updater requests are coalesced; a transition to both launcher and game closed immediately wakes the updater to process a queued release.
- No changes to the official launcher, executable, shortcuts, gameplay plugin, or launch gate. Remote HTTPS does not block game launch. A release found while YARC is open installs automatically in the next safe closed window.
- v2.0 completion notifications remain unchanged.

Offline process-transition and scheduling models, actual local HTTPS conditional revalidation, signed update and rollback, and launch-gate regression models passed. Windows fixture tests are included in setup. Actual Windows process detection and notification appearance remain to be confirmed.

## Current release feed (v1.8+)

[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains a base64-encoded signed ZIP. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains its decoded SHA-256. The installed client checks the pinned signature and all file hashes. Only v1.8+ can authenticate this feed with the epoch-2 key; the old feed remains unchanged.

Previous versions:
* [v2.0.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.0.0.zip) — verified update notification.
* [v1.9.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip) — Hybrid visual repair.
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — first-install path fix and one-time trust bootstrap.
* [v1.7.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.7.0.zip), old feed: [latest.zip.b64](latest.zip.b64)
* [v1.6.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.6.0.zip)
