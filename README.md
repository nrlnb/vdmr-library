# VDMR Launcher

**An independent Windows launcher for Vivid Dead and Moon Rhapsody.**

VDMR helps organize and launch your own locally stored copies of both games in one library.

### [⬇ Download VDMR Launcher](https://github.com/nrlnb/vdmr-library/releases/latest)

> [!WARNING]
> **Windows SmartScreen / Unknown publisher**
>
> VDMR Launcher 8.0.0 does not yet have a Windows Authenticode certificate, so Windows may display an unknown-publisher or SmartScreen warning. This warning alone is not a malware detection. The installer has a separate ECDSA signature; [verify the file before running it](#security). Do not disable your security software.
>
> **SHA-256 (VDMR-Setup.exe, 8.0.0):** `C21D07F3FAF15CA9FE987F78B1AF362B67D1437638D04EFC52B19358ADAC4530`
>
> **Русский:** сертификата Authenticode пока нет, поэтому Windows может показать «Неизвестный издатель» или предупреждение SmartScreen. Проверка файла описана в [разделе Security](#security).

Windows 10 (1809+) / 11 x64 · Per-user installer · [MIT License](LICENSE)

[Installation](#installation) | [Security](#security) | [Troubleshooting](#troubleshooting) | [Русский](#инструкция-на-русском)

> [!IMPORTANT]
> **Launcher only.**
>
> VDMR does not distribute Vivid Dead or Moon Rhapsody. Obtain your game files directly from the original developer, Kosmic91, through [itch.io](https://kosmic91.itch.io/) or [Patreon](https://www.patreon.com/Kosmic91). Then add your local copy to VDMR. GitHub Releases are reserved for the launcher and its updates.

## Installation

1. Download **VDMR-Setup.exe** from the [latest launcher release](https://github.com/nrlnb/vdmr-library/releases/latest). Review [first-install verification](#security) before opening it.
2. Choose a folder, optionally enable the desktop shortcut and click **Install**. The runtime is included; the default location does not require administrator rights.
3. Obtain your game files from the original developer and extract them if necessary.
4. Open VDMR Launcher, select the appropriate game tab, use **Add version** to add your local copy and click **Play**.

## What the launcher does

- Organizes local installations of Vivid Dead and Moon Rhapsody in one library.
- Keeps separate game installations, settings and save backups.
- Launches your locally added games, including offline use where supported by the game itself.
- Checks signed launcher update metadata and file integrity.

## Launcher updates

Use the launcher's verified update mechanism or obtain the latest verified installer from GitHub Releases. Updates apply to VDMR Launcher, not to the games. Keep local games, settings and saves separate from the application files.

## Release files

| File | Description |
| :--- | :--- |
| **VDMR-Setup.exe** | Windows launcher installer for a new installation, repair or upgrade. |
| VDMR-Setup.exe.sig and VDMR-Publisher.pub | Pre-installation verification materials. |
| Launcher.dll | Launcher update module. |
| version.txt | Signed module update metadata. |
| setup-update.dat | Signed installer update metadata. |
| integrity-*.dat | Signed inventory for the corresponding launcher build. |
| Source code (zip/tar.gz) | GitHub-generated repository snapshots, not the launcher package. |

## Security

VDMR checks signed launcher metadata and the SHA-256 inventory at startup. These checks protect an existing installation. They cannot establish trust in the first executable on their own or guarantee that separately obtained game files are safe.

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
> If the launcher reports an invalid signature or integrity mismatch, stop and obtain a verified copy. Do not disable your antivirus or bypass Windows security warnings. Only import game files from sources you trust.

## Troubleshooting

- **Launcher does not open:** run the verified installer again to repair the application files.
- **Cannot add a game:** check that your local folder contains the full game files and that enough disk space is available.
- **Report a bug:** open an [issue](https://github.com/nrlnb/vdmr-library/issues) with your launcher and Windows versions, exact error and reproduction steps. Never include passwords, tokens, private keys or personal save data.

## Инструкция на русском

VDMR Launcher — независимый лаунчер для Vivid Dead и Moon Rhapsody. Здесь распространяется только лаунчер и его обновления. Игры нужно получить у оригинального разработчика на [itch.io](https://kosmic91.itch.io/) или [Patreon](https://www.patreon.com/Kosmic91).

1. Скачай **VDMR-Setup.exe** из [актуального релиза](https://github.com/nrlnb/vdmr-library/releases/latest) и прочитай [раздел о проверке](#security).
2. Установи лаунчер.
3. Добавь свою локальную копию игры через **Add version** и нажми **Play**.

## License & credits

Games by [Kosmic91](https://kosmic91.itch.io/). Launcher by [nrlnb](https://github.com/nrlnb).

Copyright © 2026 nrlnb. The original VDMR Launcher code and documentation owned by nrlnb are licensed under the [MIT License](LICENSE). Third-party games, game assets, trademarks and dependencies are not relicensed and retain their respective terms.

VDMR Launcher is a fan-made project, not an official release by the developer of Vivid Dead or Moon Rhapsody.

## Support the original developer

- [itch.io — Kosmic91](https://kosmic91.itch.io/)
- [Patreon — Kosmic91](https://www.patreon.com/Kosmic91)
- [Discord — Moonlight Crossing](https://discord.gg/K8EFDAq)

These links lead directly to the original creator's official pages and community.

## Planned: Mod Manager

A dedicated Mod Manager is in development. It will let users create and install compatible local mod patches while keeping original game files intact. Game files must be obtained separately from the original developer.

**В разработке:** менеджер модов для создания и установки совместимых патчей на локальную копию игры без изменения оригинала.
