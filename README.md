# VDMR Launcher

**Vivid Dead & Moon Rhapsody — one library, multiple versions.**

VDMR is an independent Windows launcher for organizing and launching different game versions without keeping track of separate shortcuts and downloads manually.

### [⬇ Download the launcher](https://github.com/nrlnb/vdmr-library/releases/latest)

Windows x64 · Portable release · [MIT License](LICENSE)

[Installation](#installation) | [Release files](#release-files) | [Troubleshooting](#troubleshooting) | [Report an issue](https://github.com/nrlnb/vdmr-library/issues) | [Русский](#инструкция-на-русском)

> [!CAUTION]
> **Unofficial copies**
>
> Use the release page linked above as the project's download source. Do not trust reuploads or installers simply because they use the VDMR name. Verify the origin of the package before the first launch.

> [!IMPORTANT]
> **Only one archive is needed for a new installation.**
>
> Download Launcher-Cloud.zip from Assets. The separate DLL, metadata and previous builds are not needed for setup. This repository is currently private; downloads require authorized access.

## Installation

1. Open the [latest launcher release](https://github.com/nrlnb/vdmr-library/releases/latest).
2. Expand **Assets** and download **Launcher-Cloud.zip**.
3. Extract the entire archive to a folder on your preferred drive. Do not run the executable from inside the ZIP.
4. Open **Launcher.exe**.
5. Choose a game and version in the library. Import an existing authorized game copy or download available content through the launcher.

## What the launcher does

- Organizes Vivid Dead and Moon Rhapsody versions in one library.
- Keeps different game installations separate.
- Supports local packages and available authorized cloud downloads.
- Verifies signed update metadata and checks file integrity.
- Runs from an extracted folder as a portable desktop app.

## Release files

| File | Description |
| :--- | :--- |
| **Launcher-Cloud.zip** | Complete launcher package; download this for a new installation. |
| Launcher.dll | Launcher update module. |
| version.txt | Signed update metadata. |
| integrity-*.dat | Signed inventory of files for the corresponding build. |
| Previous-version packages | Older builds retained for reference; not the recommended installation. |
| Source code (zip/tar.gz) | GitHub-generated repository snapshots, not the launcher package. |

## Security

The v3 build includes a signed SHA-256 file inventory and Windows DLL search hardening. These checks help protect trusted installations against unauthorized update changes. The first download still needs an independently trusted source; the presence of a hash alone is not proof of authenticity.

> [!WARNING]
> **Security alerts**
>
> If the launcher reports an invalid signature or integrity mismatch, stop and obtain a verified copy. Do not disable your antivirus or bypass Windows security warnings. Report unexpected detections or verification errors.

## Troubleshooting

### The launcher does not open

- Extract the full archive into a new folder. Keep Launcher.exe and all accompanying files together.
- Check whether the package is complete and from the correct release.
- If it still fails, report the error with the launcher version and Windows version.

### A download is unavailable

- Confirm that your GitHub account has access to this repository.
- Check that the selected game or version is actually available in your library.
- Game files are separate from the launcher and may require authorized access.

### How do I update or reinstall?

Use the launcher's verified update mechanism where available, or obtain a verified current release. Back up your game saves, settings and local packages before reinstalling. Do not manually replace the signed update files with older or unofficial copies.

### How do I report a bug or suggest a feature?

Open an [issue](https://github.com/nrlnb/vdmr-library/issues). Include the launcher version, Windows version, exact error and reproduction steps. Screenshots are useful. Never include passwords, tokens, private keys or personal save data.

## Инструкция на русском

1. Открой [последний релиз](https://github.com/nrlnb/vdmr-library/releases/latest).
2. В разделе **Assets** скачай **Launcher-Cloud.zip**.
3. Проверь источник и распакуй весь архив в отдельную папку.
4. Запусти **Launcher.exe**, выбери игру и версию.

Остальные файлы релиза для первой установки не нужны. При ошибке проверки подписи или целостности не запускай подозрительные файлы.

## License & credits

Copyright © 2026 nrlnb. The original VDMR Launcher code and documentation owned by nrlnb are licensed under the [MIT License](LICENSE). Third-party games, game assets, trademarks and dependencies are not relicensed and retain their respective terms.

VDMR Launcher is a fan-made project, not an official release by the developers of Vivid Dead or Moon Rhapsody. Use only game content you have permission to access.


## Support the original developer

**Kosmic91** is the creator of both Vivid Dead and Moon Rhapsody. Please support the original development through the creator’s official pages:

- [itch.io — Kosmic91](https://kosmic91.itch.io/)
- [Patreon — Kosmic91](https://www.patreon.com/Kosmic91)

These links lead directly to the original creator, not to VDMR Launcher.
