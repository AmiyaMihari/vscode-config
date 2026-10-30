# vscode-config

Mi configuración de VS Code (`settings.json`).

## Qué tiene

- **Tema:** Dark 2026 (el que trae VS Code por defecto), pero con los **colores de código de One Dark Pro Darker**. Las reglas están copiadas dentro del `settings.json`, así que no hace falta instalar la extensión One Dark Pro.
- **Fuente:** Cascadia Code PL (de [microsoft/cascadia-code](https://github.com/microsoft/cascadia-code)).
- **Íconos:** Material Icon Theme.
- **Terminal:** bash por defecto, con perfiles para zsh, fish, tmux y pwsh.

## Cómo usarla

1. Instalar la fuente. En Arch/CachyOS: `sudo pacman -S ttf-cascadia-code`.
2. Instalar la extensión Material Icon Theme (`pkief.material-icon-theme`).
3. Copiar `settings.json` a la carpeta de VS Code:
   - Linux: `~/.config/Code/User/settings.json`
   - Windows: `%APPDATA%\Code\User\settings.json`
   - macOS: `~/Library/Application Support/Code/User/settings.json`

Ojo: eso reemplaza tus ajustes actuales; respáldalos antes.
