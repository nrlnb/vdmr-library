# VDMR Launcher

**A dedicated Windows launcher for Vivid Dead and Moon Rhapsody.**

VDMR brings game versions into one organized library, with a portable desktop interface and an update system designed to verify release integrity.

[View the latest release](https://github.com/nrlnb/vdmr-library/releases/latest) • Windows x64 • C# / .NET / WPF

## Overview

- Browse and manage supported game versions in one place.
- Use local game packages and keep version-specific installations separate.
- Download supported library content when it is available and authorized.
- Receive signed launcher updates with integrity checks.

## Getting started

1. Open the [Releases](https://github.com/nrlnb/vdmr-library/releases) page.
2. Download `Launcher-Cloud.zip` from the current launcher release.
3. Verify that the package comes from a trusted source before running it.
4. Extract the **entire** archive to a dedicated folder. Keep `Launcher.exe` beside its accompanying files.
5. Run `Launcher.exe` and choose your game and version.

Access to private release assets requires authorized GitHub access. Older release files are not intended for new installations.

## Release assets

| File | Purpose |
| --- | --- |
| `Launcher-Cloud.zip` | Complete portable launcher distribution |
| `Launcher.dll` | Launcher update module |
| `version.txt` | Signed update metadata |
| `integrity-*.dat` | Signed inventory for the corresponding launcher build |

## Security

The current v3 release adds a signed SHA-256 inventory and Windows DLL search hardening. Verification helps detect unauthorized changes to trusted launcher updates. It does not guarantee that an untrusted first download is safe. Never bypass signature or integrity warnings, and do not disable antivirus protection.

## Feedback

Use the [Issues](https://github.com/nrlnb/vdmr-library/issues) tab for bugs and feature requests. Include the launcher version, Windows version, and steps to reproduce the issue. Do not include passwords, tokens, private keys or personal save data.

## Credits

VDMR Launcher is an independent fan project and is not affiliated with the game developers. Game names, artwork and content belong to their respective rights holders. Use only game copies and content you are authorized to access.
