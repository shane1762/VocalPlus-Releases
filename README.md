# VocalPlus-Releases
Automatic releases and updates for YARG Vocal+

## Current test release: v1.8.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.8.0.zip).

Close YARG and the official YARC Launcher completely, extract the full ZIP, and run Setup.cmd once. If v1.7 stopped at "Unexpected official metadata source or executable", simply retry using this full package. Do not edit the official launcher settings manually. Setup reuses a compatible existing loader and preserves Vocal+ settings.

### v1.8 first-install compatibility fix
A real b4522 installation exposed an official root-relative executable spelling: `./YARG.exe`. The install gate, adapter and recovery checks now recognize this, `YARG.exe`, and the equivalent Windows dot-backslash spelling. All other executable paths remain rejected. The exact original spelling is stored for removal. Gameplay and scoring are unchanged.

### Release trust rotation
The previous development signing key is no longer available. With the maintainer's approval, v1.8 is signed by a replacement RSA-3072 key with a private recovery backup. A one-time manual installation of v1.8 is required; existing v1.7 clients cannot automatically authenticate a new signer. The old feed remains unchanged and the exact old default is migrated during manual setup. Custom feeds and explicit opt-outs are preserved.

## Current release feed (v1.8+)
[latest-v2.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest-v2.zip.b64) contains a base64-encoded signed ZIP. The installed client verifies the pinned signature and complete file hashes before accepting upgrades. [latest-v2.sha256.txt](latest-v2.sha256.txt) provides independent download verification. Future releases on this feed must preserve the signing key and increment the version. No private signing key is published.

The path regression, source parity, signed ZIP, local HTTPS, same-key update model, cross-key rejection and recovery models passed. Windows self-tests are included; the actual corrected Windows setup and launcher/game activation remain to be confirmed.

Legacy releases:
* [v1.7.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.7.0.zip), old feed: [latest.zip.b64](latest.zip.b64)
* [v1.6.0](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.6.0.zip)
