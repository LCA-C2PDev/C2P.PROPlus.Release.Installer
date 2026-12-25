# C2P.PROPlus.Installer

Official full installer for Call2Prayer PROPlus stable releases.

Current installer **2026.12.24.2** includes a patched build of PROPlus **2026.12.23.1**. It fixes USB Actuator loading during offline activation, gives specific validation messages and protects existing activation during retries. The in-app update feed is unchanged.

[Download the latest Call2Prayer PROPlus installer](https://github.com/LCA-C2PDev/C2P.PROPlus.Release.Installer/releases/latest/download/C2P.PROPlus.Setup.Latest.exe)

[View installer release v2026.12.24.2](https://github.com/LCA-C2PDev/C2P.PROPlus.Release.Installer/releases/tag/v2026.12.24.2)

[End User License Agreement](EULA-v2026.12.14.4.md)

To create or refresh the PROPlus desktop icon, select **Create a desktop shortcut** during setup.

The full Windows x64 installer includes the application, updater and media library. The installer uses a self-signed LC Acoustics certificate, so Windows may display a publisher warning.

[Download the SHA-256 checksum](https://github.com/LCA-C2PDev/C2P.PROPlus.Release.Installer/releases/download/v2026.12.24.2/C2P.PROPlus.Setup.v2026.12.24.2.exe.sha256.txt)

## Offline activation

1. Ask LC Acoustics for your issued LICENSE.c2pl, CLOUDLINX.c2p and C2P.Activation.c2pa. Obtain the activation password separately. Have the files available locally before visiting an offline site.
2. Run Setup under the Windows account that will run PROPlus. Place a working copy of C2P.Activation.c2pa beside LICENSE.c2pl. Setup attempts to remove that copy after activation.
3. Choose **Activate now**, select the license and CLOUDLINX files, then enter the password when prompted. Contact support for a replacement package if yours has expired.
4. If you choose **Finish later** at the password prompt, reopen PROPlus under the same account to resume a pending first activation. If you skipped file selection, rerun Setup.

For a repair or upgrade with a working activation, keep the existing activation. Never post site files or passwords in GitHub issues.