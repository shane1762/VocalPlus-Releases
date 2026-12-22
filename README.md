# VocalPlus-Releases
Automatic releases and updates for YARG Vocal+

## Current test release: v1.6.0

[Download the signed installer ZIP](https://github.com/shane1762/VocalPlus-Releases/raw/refs/heads/main/YARG_VocalPlus_v1.6.0.zip).

Extract the entire ZIP and run Setup.cmd once on Windows. Read the included README and setup confirmation before proceeding. Launch Nightly using the official YARC Launcher afterwards. Vocal+ checks for signed upgrades in the background and applies a newer valid release when YARG and YARC are closed. Normal compatible Nightly restoration uses the existing local launch gate.

## Release feed

The stable HTTPS endpoint is [latest.zip.b64](https://raw.githubusercontent.com/shane1762/VocalPlus-Releases/main/latest.zip.b64). It holds a base64-encoded signed ZIP. The client verifies the pinned RSA release signature and exact file hashes before accepting an upgrade; the SHA-256 checksum is provided for independent download verification.

The v1.6 package passed independent signature, local HTTPS, recovery and update-selection model tests. Windows PowerShell, actual Unity gameplay, and real YARC/Nightly upgrade workflows have not yet been validated end to end. Experimental software; future launcher or game changes can require compatibility work. The private signing key is not published.
