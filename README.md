# Hackintosh Chime Boot Sound (Carillon)

![Captura de pantalla 2025-04-17 a las 15 32 14](https://github.com/user-attachments/assets/dac8358c-245e-4f8d-92c7-068e7c4acb10)

**Carillon** is an open-source macOS utility that brings the classic Mac startup chime to Hackintosh systems via a background `LaunchDaemon` service.

## Installation

1. Make hidden files visible in Finder: `defaults write com.apple.Finder AppleShowAllFiles true && killall Finder`
2. Copy `Carillon` to `/usr/local/bin/` and `com.nicoswd.Carillon.plist` to `/Library/LaunchDaemons/`.
3. Apply required root ownership and execution permissions via Terminal.
4. Load the daemon: `sudo launchctl load /Library/LaunchDaemons/com.nicoswd.Carillon.plist` (or reboot).
5. Hide system files again if desired: `defaults write com.apple.Finder AppleShowAllFiles false && killall Finder`

## Uninstallation

Run these commands in Terminal:
```bash
sudo launchctl unload /Library/LaunchDaemons/com.nicoswd.Carillon.plist
sudo rm -f /usr/local/bin/Carillon
sudo rm -f /Library/LaunchDaemons/com.nicoswd.Carillon.plist
```

## Notes & Credits
* Place the `.plist` in `/Library/LaunchDaemons/` to bypass SIP restrictions. OpenCore users can alternatively use `AudioDxe.efi`.
* Created by **Nicoswd** (`Nicoswd-Carillon`).


