# VocalPlus-Releases

Automatic signed releases and updates for YARG Vocal+.

## Current test release: v2.5.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.5.0.zip).

Existing v2.4 installations are eligible to install this signed gameplay-plugin update while the official YARC Launcher is open, YARG is idle, and the gate is healthy. Older releases may require both applications closed once. New installations: extract the full ZIP and run Setup.cmd once.

### v2.5 lyric customization

- Six color themes; independent unsung, active, completed, upcoming, pitch-label, and panel colors.
- Selectable Windows typefaces (safe default fallback), main/upcoming/pitch weight, lyric alignment, shadow/outline effects and thickness.
- Caption panel styles, width/height/opacity, Hybrid on-highway placement, solo Full upper/center/lower placement.
- Pitch labels above/on/below the note with independent background opacity, size, spacing, and collision handling. Native replacement checks whether its pitch label will actually be visible.
- Active-syllable or progressive-fill highlighting; existing Enhanced, Hybrid and Full modes retained.
- In-game and fallback settings updated. Existing settings persist; new controls default to the classic appearance. Native scoring and original native text measurements are unchanged.
- 227 offline regression assertions passed, including 2,160 geometry configurations, settings wiring, native gate/recovery models, signed archive and HTTPS delivery. The C# timing/appearance fixture and game-specific compilation run during installation; actual Windows/Unity gameplay and visual behavior remain unverified.

## Current release feed (v1.8+)

[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains the signed ZIP in base64. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains its decoded SHA-256. Existing epoch-2 signing key, native gate, and legacy feed unchanged.

Previous releases:
* [v2.4.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.4.0.zip) — native adapter updates.
* [v2.3.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.3.0.zip) — live gate policy upgrades.
* [v2.2.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.2.0.zip) — open-launcher signed updates.
* [v2.1.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.1.0.zip) — launcher-open update checks.
* [v2.0.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.0.0.zip) — update notifications.
* [v1.9.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip) — Hybrid visual repair.
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — trust bootstrap.
