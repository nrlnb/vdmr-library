# VDMR Launcher

**One launcher for Vivid Dead and Moon Rhapsody.**

Choose a game, manage its versions and launch it from one Windows desktop application.

**[⬇ Download VDMR Launcher](https://github.com/nrlnb/vdmr-library/releases/latest)** · Windows x64 · Portable

[Quick start](#quick-start) · [Features](#features) · [FAQ](#faq) · [Report a problem](https://github.com/nrlnb/vdmr-library/issues) · [Русский](#быстрый-старт)

## Quick start

1. Open the **[latest release](https://github.com/nrlnb/vdmr-library/releases/latest)**.
2. In **Assets**, download **`Launcher-Cloud.zip`**.
3. Confirm the package is from a trusted source, then extract the **entire ZIP** into a new folder.
4. Open **Launcher.exe** from that folder.
5. Choose your game and version. Use your existing authorized game files, or download available content through the launcher.

> [!IMPORTANT]
> For a first installation, you only need the full launcher ZIP. Do not download the DLL, update metadata, source-code archives or older backup packages separately. Keep the extracted launcher files together.

## Features

- **Game library:** manage Vivid Dead and Moon Rhapsody in one place.
- **Version selection:** keep different game versions in separate installations.
- **Portable setup:** extract the launcher to a folder of your choice.
- **Local and cloud content:** import existing game packages or download available authorized releases.
- **Verified updates:** the launcher checks signed update information and file integrity.

## FAQ

**Which file should I download?**  
`Launcher-Cloud.zip`. It contains the complete launcher. The other release files are for the update system or older builds.

**Does the launcher include the games?**  
The launcher and game files are separate. Availability depends on your library and access permissions.

**Why can't I open a download link?**  
This repository is private. Sign in to GitHub with an account that has authorized access.

**Something is not working. What should I do?**  
Make sure you extracted the whole archive and kept its files together. If the problem persists, open an [issue](https://github.com/nrlnb/vdmr-library/issues) with your launcher version, Windows version, error message and steps to reproduce it. Do not share passwords, tokens, private keys or personal save data.

## Release files

| File | What it is for |
| --- | --- |
| `Launcher-Cloud.zip` | **Full launcher for new users** |
| `Launcher.dll` | Launcher update module |
| `version.txt` | Signed update metadata |
| `integrity-*.dat` | Signed file inventory |
| Older version files | Previous builds, not needed for a new installation |

## Security

The v3 release uses a signed SHA-256 inventory and Windows DLL search hardening. Verification helps detect unauthorized changes to trusted launcher updates. It cannot guarantee that an untrusted first download is safe. Never bypass signature or integrity warnings or disable antivirus protection.

## Быстрый старт

1. Открой [последний релиз](https://github.com/nrlnb/vdmr-library/releases/latest).
2. Скачай `Launcher-Cloud.zip` из раздела **Assets**.
3. Убедись, что архив получен из доверенного источника. Распакуй его полностью в отдельную папку.
4. Запусти **Launcher.exe** и выбери игру и версию.

Другие файлы релиза скачивать отдельно не нужно. Доступ к приватному репозиторию требуется для загрузки.

## Credits

VDMR Launcher is an independent fan project and is not affiliated with the game developers. Game names, artwork and content belong to their respective rights holders. Use only game copies and content you are authorized to access.
