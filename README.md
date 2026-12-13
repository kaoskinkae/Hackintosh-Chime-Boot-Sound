# Hackintosh Chime Boot Sound (Carillon)

> **Original work and credits**
>
> **Nicoswd** created the Carillon executable and launch daemon distributed as `nicoswd-Carillon.zip`. This guide covers installation and removal of that package.

[![version · 1.1b](https://img.shields.io/badge/version-1.1b-166b72?style=flat)](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound/releases) [![GitHub release downloads](https://img.shields.io/github/downloads/kaoskinkae/Hackintosh-Chime-Boot-Sound/total?label=downloads&color=385878)](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound/releases)

![Screenshot](https://github.com/user-attachments/assets/dac8358c-245e-4f8d-92c7-068e7c4acb10)

**Carillon** is an open-source macOS utility that brings the classic Mac startup chime to Hackintosh systems via a background `LaunchDaemon` service.

## Installation

Open [nicoswd-Carillon.zip (v1.1b)](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound/releases/tag/v1.1b). Check that your package contains the **Carillon executable** and **com.nicoswd.Carillon.plist**. For the AIFF-based setup, see [Carillon for Sonoma and Sequoia](https://github.com/kaoskinkae/carillon-Sequoia-).

1. Inspect the daemon configuration with `plutil -p com.nicoswd.Carillon.plist`. Confirm that it points to the executable below and that you trust its source.
2. In Finder, use **Go → Go to Folder** to copy `Carillon` to `/usr/local/bin/` and the plist to `/Library/LaunchDaemons/`. Preserve any existing files before replacing them.
3. Set permissions and load the daemon once.

```bash
sudo chown root:wheel /usr/local/bin/Carillon /Library/LaunchDaemons/com.nicoswd.Carillon.plist
sudo chmod 755 /usr/local/bin/Carillon
sudo chmod 644 /Library/LaunchDaemons/com.nicoswd.Carillon.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.nicoswd.Carillon.plist
```

Restart and check playback with your usual audio output.

## Uninstallation

Only remove files installed by this procedure.
```bash
sudo launchctl bootout system /Library/LaunchDaemons/com.nicoswd.Carillon.plist
sudo rm -f /usr/local/bin/Carillon
sudo rm -f /Library/LaunchDaemons/com.nicoswd.Carillon.plist
```

## Notes
* OpenCore users can alternatively use `AudioDxe.efi`.

[Verify the ZIP checksum](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md#hackintosh-chime-boot-sound) · [Creator directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md)

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
