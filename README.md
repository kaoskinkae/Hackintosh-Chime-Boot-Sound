# Hackintosh Chime Boot Sound (Carillon)

![Captura de pantalla 2025-04-17 a las 15 32 14](https://github.com/user-attachments/assets/dac8358c-245e-4f8d-92c7-068e7c4acb10)


**Carillon** es una utilidad de código abierto para macOS que reproduce el clásico sonido de inicio de Mac en equipos Hackintosh mediante un `LaunchDaemon` nativo antes de la pantalla de inicio.

## Instalación rápida

1. **Mostrar archivos ocultos** (si es necesario):
   ```bash
   defaults write com.apple.Finder AppleShowAllFiles true && killall Finder
   ```

2. **Copiar archivos**:
   * Mueve `Carillon` a `/usr/local/bin/`
   * Mueve `com.nicoswd.Carillon.plist` a `/Library/LaunchDaemons/`

3. **Asignar permisos en la Terminal**:
   ```bash
   sudo chown root:wheel /usr/local/bin/Carillon
   sudo chmod +x /usr/local/bin/Carillon
   sudo chown root:wheel /Library/LaunchDaemons/com.nicoswd.Carillon.plist
   ```

4. **Cargar el daemon** (o reinicia tu equipo):
   ```bash
   sudo launchctl load /Library/LaunchDaemons/com.nicoswd.Carillon.plist
   ```

5. *(Opcional)* **Ocultar archivos de nuevo**:
   ```bash
   defaults write com.apple.Finder AppleShowAllFiles false && killall Finder
   ```

## Desinstalación

Ejecuta en la Terminal:
```bash
sudo launchctl unload /Library/LaunchDaemons/com.nicoswd.Carillon.plist
sudo rm -f /usr/local/bin/Carillon
sudo rm -f /Library/LaunchDaemons/com.nicoswd.Carillon.plist
```

## Créditos
* Creado por **Nicoswd** (`Nicoswd-Carillon`).










