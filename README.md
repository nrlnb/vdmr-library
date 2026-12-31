# VDMR Launcher

**Vivid Dead & Moon Rhapsody — one library, multiple versions.**

VDMR is an independent Windows launcher for organizing and launching game versions already stored on your computer.

### [⬇ Download VDMR-Setup.exe · 5.0](https://github.com/nrlnb/vdmr-library/releases/download/launcher-v5/VDMR-Setup.exe)

Windows 10 (1809+) / 11 x64 · Per-user installer · [MIT License](LICENSE)

[Installation](#installation) | [Local game versions](#local-game-versions) | [Release files](#release-files) | [Troubleshooting](#troubleshooting) | [Русский](#инструкция-на-русском)

> [!IMPORTANT]
> **Bring your own game files.**
>
> VDMR is a launcher, not a game distribution service. Obtain Vivid Dead and Moon Rhapsody separately from authorized sources before adding them to your library. Game downloads through GitHub are being discontinued. GitHub Releases are reserved for the launcher itself and its updates. No game files are included in the installer.

> [!CAUTION]
> **Unofficial copies**
>
> Use the release page linked above as the project's launcher download source. Do not trust reuploads or installers simply because they use the VDMR name. Verify the origin of the package before the first launch.

## Installation

1. Download [VDMR-Setup.exe](https://github.com/nrlnb/vdmr-library/releases/download/launcher-v5/VDMR-Setup.exe) from the [launcher release](https://github.com/nrlnb/vdmr-library/releases/tag/launcher-v5). Review [first-install verification](#security) before opening it.
2. Choose a folder, optionally enable the desktop shortcut and click **Install**. The runtime is included; no separate .NET installation is needed. The default location does not require administrator rights.
3. Obtain your game files separately and extract them if necessary.
4. Open **VDMR Launcher**, select the correct game tab and use **Add version** to add your local copy. Select the imported version and click **Play**.

## Local game versions

- Vivid Dead and Moon Rhapsody can be organized in the same library.
- The launcher does not grant ownership of games or access to paid releases. Obtain each version separately from its original developer or another authorized source.
- Previously installed local copies can remain in your library. Keep a backup of your saves before switching versions.
- You can play an already prepared local copy offline.
- Older launcher builds may still display a Download button; remote game download support is being discontinued. Use local files instead.

## Updating the launcher

Use the launcher's verified update mechanism or download a verified current installer from GitHub Releases. Updates apply to VDMR Launcher, not to Vivid Dead or Moon Rhapsody. Keep your local games, settings and saves separate from the application files.

If you are updating from 4.0, open **Settings → Game files → Check and install**. Wait for the restart message, then close and reopen the launcher. To remove the unused bundled GitHub CLI files as well, run the verified 5.0 installer in the same folder. No GitHub account is required.

## What the launcher does

- Organizes local Vivid Dead and Moon Rhapsody versions in one library.
- Keeps different game installations separate.
- Launches versions you have already obtained and added locally.
- Verifies signed launcher update metadata and checks file integrity.
- Keeps settings, user-added games and save backups outside the application folder.

## Release files

| File | Description |
| :--- | :--- |
| **VDMR-Setup.exe** | Windows installer for a new installation, repair or upgrade. |
| VDMR-Setup.exe.sig and VDMR-Publisher.pub | Optional pre-installation verification materials. |
| Launcher.dll | Launcher update module. |
| version.txt | Signed module update metadata. |
| setup-update.dat | Signed version, expiry, size and digest for the installer. |
| integrity-*.dat | Signed inventory of files for the corresponding launcher build. |
| Previous-version packages | Older launcher builds retained for reference; not the recommended installation. |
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
> **Security alerts**
>
> If the launcher reports an invalid signature or integrity mismatch, stop and obtain a verified copy. Do not disable your antivirus or bypass Windows security warnings. Report unexpected detections or verification errors. Only import game files from sources you trust.

## Troubleshooting

### The launcher does not open

- Run the verified installer again to repair the application files.
- Check whether the package is complete and from the correct release.
- If it still fails, report the error with the launcher version and Windows version.

### A game version is missing

- Obtain the game version separately and add your local copy using **Add version**.
- Check that the selected folder contains the complete game files and that you have enough disk space.
- Do not use the legacy GitHub game download option.

### How do I update or reinstall?

Use the launcher's verified update mechanism or obtain a verified current release. Back up your game saves, settings and local packages before reinstalling. Do not manually replace the signed update files with older or unofficial copies.

### How do I report a bug or suggest a feature?

Open an [issue](https://github.com/nrlnb/vdmr-library/issues). Include the launcher version, Windows version, exact error and reproduction steps. Screenshots are useful. Never include passwords, tokens, private keys or personal save data.

## Инструкция на русском

**Важно:** VDMR Launcher предназначен только для организации и запуска уже скачанных игр. Игры не входят в установщик. Загрузка игровых версий через GitHub прекращается; GitHub используется только для самого лаунчера и его обновлений.

1. Скачай [VDMR-Setup.exe](https://github.com/nrlnb/vdmr-library/releases/download/launcher-v5/VDMR-Setup.exe) и прочитай [раздел о проверке](#security).
2. Выбери папку, при желании добавь ярлык на рабочий стол и нажми **Установить**.
3. Скачай нужную версию игры отдельно из разрешённого источника и при необходимости распакуй её.
4. Открой лаунчер, выбери Vivid Dead или Moon Rhapsody, нажми **Add version**, добавь локальную копию и нажми **Play**.

Для обновления лаунчера используй встроенную проверку обновлений или актуальный проверенный установщик из GitHub Releases. Установленные игры и сохранения не нужно скачивать заново. При смене версии сделай резервную копию сохранений.

## License & credits

Games by [Kosmic91](https://kosmic91.itch.io/). Launcher by [nrlnb](https://github.com/nrlnb).

Copyright © 2026 nrlnb. The original VDMR Launcher code and documentation owned by nrlnb are licensed under the [MIT License](LICENSE). Third-party games, game assets, trademarks and dependencies are not relicensed and retain their respective terms.

VDMR Launcher is a fan-made project, not an official release by the developers of Vivid Dead or Moon Rhapsody. Use only game content you have permission to access.

## Support the original developer

**Kosmic91** is the creator of both Vivid Dead and Moon Rhapsody. Please support the original development through the creator's official pages:

- [itch.io — Kosmic91](https://kosmic91.itch.io/)
- [Patreon — Kosmic91](https://www.patreon.com/Kosmic91)

These links lead directly to the original creator, not to VDMR Launcher.
