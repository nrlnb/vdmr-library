# VDMR Launcher

**Vivid Dead & Moon Rhapsody — one library, multiple versions.**

VDMR is an independent Windows launcher for organizing and launching different game versions without keeping track of separate shortcuts and downloads manually.

### [⬇ Download VDMR-Setup.exe · 5.0](https://github.com/nrlnb/vdmr-library/releases/download/launcher-v5/VDMR-Setup.exe)

Windows 10 (1809+) / 11 x64 · Per-user installer · [MIT License](LICENSE)

[Installation](#installation) | [Release files](#release-files) | [Troubleshooting](#troubleshooting) | [Report an issue](https://github.com/nrlnb/vdmr-library/issues) | [Русский](#инструкция-на-русском)

> [!CAUTION]
> **Unofficial copies**
>
> Use the release page linked above as the project's download source. Do not trust reuploads or installers simply because they use the VDMR name. Verify the origin of the package before the first launch.

> [!IMPORTANT]
> **One installer includes the runtime.**
>
> Download **VDMR-Setup.exe**. No separate .NET installation, DLL downloads or ZIP extraction are needed. Game files are downloaded separately.

## Installation

1. Download [VDMR-Setup.exe](https://github.com/nrlnb/vdmr-library/releases/download/launcher-v5/VDMR-Setup.exe) from the [launcher release](https://github.com/nrlnb/vdmr-library/releases/tag/launcher-v5). Review [first-install verification](#security) before opening it.
2. Choose a folder, optionally enable the desktop shortcut and click **Install**. The default location does not require administrator rights.
3. Open **VDMR Launcher**, choose a game and version, and click **Download**. After verification, click **Play**. Public downloads work without a GitHub account.
4. To play an installed copy offline, keep **Settings → Game files → Auto** selected.

| Game | Available versions |
| :--- | :--- |
| **Vivid Dead** | 0.4.1, 0.4, 0.3.3, 0.3, 0.2.1, 0.2, 0.1.3 |
| **Moon Rhapsody** | 3.1.3, 3.1.2, 3.1.1, 3.0.3, 3.0.0, 2.2, 2.1.4, 1.3.1 |

Allow at least 3 GB of free space when preparing a game. The installer and the [game data](https://github.com/nrlnb/vdmr-library/releases/tag/games-v1) are separate releases.

## Updating from 4.0

Open **Settings → Game files → Check and install**. Wait for the restart message, then close and reopen the launcher. Check that the settings page says **v5.0**. Your downloaded games stay in place.

This update removes GitHub sign-in from the launcher. The in-app update changes the module only. To remove the unused bundled GitHub CLI files as well, run the verified 5.0 installer in the same folder. It also lets you create a desktop shortcut. No GitHub account is required.

## What the launcher does

- Organizes Vivid Dead and Moon Rhapsody versions in one library.
- Keeps different game installations separate.
- Supports local packages and available authorized cloud downloads.
- Verifies signed update metadata and checks file integrity.
- Keeps settings, user-added games and save backups outside the application folder.

## Release files

| File | Description |
| :--- | :--- |
| **VDMR-Setup.exe** | Windows installer for a new installation, repair or upgrade. |
| VDMR-Setup.exe.sig and VDMR-Publisher.pub | Optional pre-installation verification materials. |
| *.vdpart | Shared game data. The launcher fetches the parts needed by your selection. |
| Launcher.dll | Launcher update module. |
| version.txt | Signed module update metadata. |
| setup-update.dat | Signed version, expiry, size and digest for the installer. |
| integrity-*.dat | Signed inventory of files for the corresponding build. |
| Previous-version packages | Older builds retained for reference; not the recommended installation. |
| Source code (zip/tar.gz) | GitHub-generated repository snapshots, not the launcher package. |

## Security

VDMR checks signed metadata and the SHA-256 inventory at startup, then verifies each prepared game. These checks protect an existing installation. They cannot establish trust in the first executable on their own.

<details>
<summary>Verify the installer before opening it with Windows PowerShell</summary>

This build has a detached ECDSA P-256 signature, without a Windows Authenticode certificate. Windows may show an unknown publisher. Obtain the publisher key fingerprint independently from the maintainer, outside this GitHub account. If you have no trusted fingerprint, stop. A fingerprint copied only from this page would not protect against a compromised repository.

Save the installer, its .sig and the public .pub file in one folder. Open Windows PowerShell in that folder, compare your independently trusted fingerprint with the one in the command, and run the following check. It does not launch the installer.

```powershell
$ErrorActionPreference='Stop'
$root=(Get-Location).Path
$public=Join-Path $root 'VDMR-Publisher.pub'
$file=Join-Path $root 'VDMR-Setup.exe'
if((Get-FileHash -LiteralPath $public -Algorithm SHA256).Hash -ne '4043CDAC15FEA8B8C98647BF328DA05EA418530A3D19283B8FB934383F82BF80'){throw 'Untrusted public key'}
$key=[Security.Cryptography.CngKey]::Import([IO.File]::ReadAllBytes($public),[Security.Cryptography.CngKeyBlobFormat]::EccPublicBlob)
$verifier=[Security.Cryptography.ECDsaCng]::new($key)
$stream=[IO.File]::OpenRead($file)
try{
 $verifier.HashAlgorithm=[Security.Cryptography.CngAlgorithm]::Sha256
 if(!$verifier.VerifyData($stream,[IO.File]::ReadAllBytes("$file.sig"))){throw 'Invalid installer signature'}
 'VDMR signature verified'
}finally{$stream.Dispose();$verifier.Dispose();$key.Dispose()}
```

Proceed only if the expected release and key are trusted and verification succeeds.

</details>

> [!WARNING]
> **Security alerts**
>
> If the launcher reports an invalid signature or integrity mismatch, stop and obtain a verified copy. Do not disable your antivirus or bypass Windows security warnings. Report unexpected detections or verification errors.

## Troubleshooting

### The launcher does not open

- Run the verified installer again to repair the application files.
- Check whether the package is complete and from the correct release.
- If it still fails, report the error with the launcher version and Windows version.

### A download is unavailable

- Check your connection to GitHub Releases and the free space on the selected drive.
- Check that the selected game or version is actually available in your library.
- The 13 game data files are managed by the launcher. Avoid renaming or merging them.

### How do I update or reinstall?

Use the launcher's verified update mechanism where available, or obtain a verified current release. Back up your game saves, settings and local packages before reinstalling. Do not manually replace the signed update files with older or unofficial copies.

### How do I report a bug or suggest a feature?

Open an [issue](https://github.com/nrlnb/vdmr-library/issues). Include the launcher version, Windows version, exact error and reproduction steps. Screenshots are useful. Never include passwords, tokens, private keys or personal save data.

## Инструкция на русском

1. Скачай [VDMR-Setup.exe](https://github.com/nrlnb/vdmr-library/releases/download/launcher-v5/VDMR-Setup.exe) и прочитай [раздел о проверке](#security).
2. Выбери папку, при желании добавь ярлык на рабочий стол и нажми **Установить**.
3. Открой лаунчер, выбери игру и версию, нажми **Скачать**. После проверки файлов нажми **Играть**.

**Обновление с 4.0**. Открой **Настройки → Файлы игр → Проверить и установить**. После сообщения о готовности закрой и снова открой лаунчер. В настройках появится **v5.0**. Игры заново скачивать не нужно.

Кнопка входа в GitHub убрана. Обновление из 4.0 заменяет только модуль программы. Чтобы удалить и оставшиеся файлы GitHub CLI или добавить ярлык на рабочий стол, запусти проверенный установщик 5.0 и выбери прежнюю папку.

Для публичных загрузок вход в GitHub не нужен. Для игры без сети оставь режим **Настройки → Файлы игр → Авто**. При смене версии сделай резервную копию сохранений.

## License & credits

Games by [Kosmic91](https://kosmic91.itch.io/). Launcher by [nrlnb](https://github.com/nrlnb).

Copyright © 2026 nrlnb. The original VDMR Launcher code and documentation owned by nrlnb are licensed under the [MIT License](LICENSE). Third-party games, game assets, trademarks and dependencies are not relicensed and retain their respective terms.

VDMR Launcher is a fan-made project, not an official release by the developers of Vivid Dead or Moon Rhapsody. Use only game content you have permission to access.


## Support the original developer

**Kosmic91** is the creator of both Vivid Dead and Moon Rhapsody. Please support the original development through the creator’s official pages:

- [itch.io — Kosmic91](https://kosmic91.itch.io/)
- [Patreon — Kosmic91](https://www.patreon.com/Kosmic91)

These links lead directly to the original creator, not to VDMR Launcher.
