# Window Switcher

Window-Switcher offers customizable hotkeys for quickly switching windows and apps on Windows OS:

1. **`Alt+\` (Backtick)`**: switch between windows of the same app.
2. **`Alt+Tab`**: switch between open windows in a **6-column iOS dark-mode translucent pill grid** with arrow-key navigation, **live tab count badges** (with `'s` disambiguation for duplicate counts), and **File Explorer folder-name badges**. *(disabled by default — enable in `window-switcher.ini`)*

![demo](./assets/demo.gif)

**💡 Hold down the `Alt` key and tap `` ` `` (Backtick) / `Tab` (or use the Arrow keys) to cycle through windows/apps. Press `Alt + `(Backtick)/Tab` and release both keys to switch to the last active window/app.**

## Installation

1. **Download:** Visit the [GitHub Releases](https://github.com/SidhuManbirSingh/window-switcher/releases) page and download the `window-switcher-*-windows-*.zip` file.
2. **Extract:** Unzip the downloaded file and extract `window-switcher.exe` to your preferred location.
3. **Launch:** `window-switcher.exe` is a standalone executable—no installation is required, just double-click the file to run it.

For the tech-savvy, here's a one-liner to automate the installation:
```ps1
iwr -useb https://raw.githubusercontent.com/SidhuManbirSingh/window-switcher/main/install.ps1 | iex
```

## Configuration

Window-Switcher offers various customization options to tailor its behavior to your preferences. You can define custom keyboard shortcuts, enable or disable specific features, and fine-tune settings through a configuration file.

To personalize Window-Switcher, you'll need a configuration file named `window-switcher.ini`. This file should be placed in the same directory as the `window-switcher.exe` file. Once you've made changes to the configuration, make sure to restart Window-Switcher so your new settings can take effect.

Here is the default configuration (set `enable = yes` under `[switch-apps]` to use the `Alt+Tab` grid switcher):

```ini
# Whether to show trayicon, yes/no
trayicon = yes

[switch-windows]

# Hotkey to switch windows
hotkey = alt+`

# List of hotkey conflict apps
# e.g. game1.exe,game2.exe
blacklist =

# Ignore minimal windows
ignore_minimal = no

# Only switch within the current virtual desktops: yes/no/auto
only_current_desktop = auto

# Group normal Chrome/Edge windows from different profiles together.
# PWA windows are unaffected.
merge_browser_profiles = no

[switch-apps]

# Whether to enable switching apps
enable = no

# Hotkey to switch apps
hotkey = alt+tab

# Ignore minimal windows
ignore_minimal = no

# Only switch apps within the current virtual desktops: yes/no/auto
only_current_desktop = auto
```

## Running as Administrator (Optional)

Window-Switcher works in standard user mode by default. Launch Window-Switcher in administrator mode to also manage applications running in administrator mode (such as Task Manager or elevated terminals).

**Important:** If you enable the startup option while running in standard user mode, Window-Switcher will launch in standard mode upon system reboot. To ensure startup with admin privileges, launch Window-Switcher as administrator first before enabling startup from the system tray menu.

## License

Copyright (c) 2023-2026 window-switcher developers.

window-switcher is made available under the terms of the MIT License, at your option.

See the [LICENSE](./LICENSE) file for license details.
