# VocalPlus-Releases

Automatic signed releases and updates for YARG Vocal+.

## Current test release: v2.6.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.6.0.zip).

Existing v2.5 installations are eligible to install this signed gameplay-plugin update while the official YARC Launcher is open, YARG is idle, and the gate is healthy. Older releases may require both applications closed once. New installations: extract the full ZIP and run Setup.cmd once.

### v2.6 singer profiles, appearance presets and preview

- Each saved YARG singer profile has independent Vocal+ settings, keyed by the profile UUID; first use inherits Default. The game profile documents are untouched.
- Automatically selects the owner of the vocal highway when a song begins. Shared harmony highways retain one visual style; the other singers' saved settings are not overwritten.
- Choose a singer when editing in the main menu. Quick settings edit the current song's singer.
- Save, apply, rename, overwrite and delete named appearance presets; applying a preset copies its settings to the selected singer only.
- Animated appearance preview in the in-game settings, using an original sample phrase and the gameplay styling helpers.
- Independent letter spacing controls for main lyrics, upcoming lyrics and pitch labels (-10% to +35%); complex scripts retain native text shaping.
- 242 offline regression assertions passed, including profile isolation, 300 tracking configurations, signed package verification and update workflow models. C# fixture and plugin compilation run at installation; real Windows/YARG gameplay and menu rendering are not verified here.

## Current release feed (v1.8+)

[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains the signed ZIP in base64. [latest-v2.sha256.txt](latest-v2.sha256.txt) contains its decoded SHA-256. Existing epoch-2 signing key, native gate, and legacy feed unchanged.

Previous releases:
* [v2.5.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.5.0.zip) — lyric customization.
* [v2.4.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.4.0.zip) — native adapter updates.
* [v2.3.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.3.0.zip) — live gate policy upgrades.
* [v2.2.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.2.0.zip) — open-launcher signed updates.
* [v2.1.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.1.0.zip) — launcher-open update checks.
* [v2.0.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v2.0.0.zip) — update notifications.
* [v1.9.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.9.0.zip) — Hybrid visual repair.
* [v1.8.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip) — trust bootstrap.
