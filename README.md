# VocalPlus-Releases
Automatic releases and updates for YARG Vocal+

## Current test release: v1.9.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip).

Existing v1.8 installations automatically upgrade through the epoch-2 feed when YARG and the official YARC Launcher are closed. Fresh installations: extract the full ZIP and run Setup.cmd once. No change to the release signing key or compatibility baseline.

### v1.9 Hybrid visual repair

- Hide YARG's separate native HUD lyric bar in Hybrid and Full Karaoke. Restore it in Enhanced or on fallback.
- Keep the optional highway lyric setting independent of the native HUD.
- Draw optional pitch captions using current pooled-note positions and the official vocal camera framing. No cloned lyric meshes.
- Larger bold current/upcoming captions, brighter color and shadow, and dark pitch-caption backgrounds.

The official b4522 source and managed metadata, offline visual policy/geometry models, signed archive, HTTPS transfer, queued update, and recovery regression models were checked. Actual Windows compilation and in-game visual behavior still require confirmation. The on-PC updater retains the previous plugin if compilation or compatibility checks fail.

## Current release feed (v1.8+)

[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains a base64-encoded signed ZIP. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains the decoded ZIP SHA-256. The installed client checks the pinned signature and all file hashes. Only v1.8+ can authenticate this feed with the epoch-2 key; the old feed remains unchanged.

Previous versions:
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — first-install path fix and one-time trust bootstrap.
* [v1.7.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.7.0.zip), old feed: [latest.zip.b64](latest.zip.b64)
* [v1.6.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.6.0.zip)
