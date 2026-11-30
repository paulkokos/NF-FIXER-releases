# NF-FIXER: downloads

A small Windows companion app for **Navy Field / FleetMission**. It runs next to the game client and adds:

- server ping
- a game launcher and kill switch (button and Ctrl+End)
- a battle switch that brings the game to the front when a battle starts or ends
- a live FPS counter over the game window
- a Battle Mode lock key with sounds
- a **Game health** tab with a crash watchdog, memory monitor and crash history

Based on the original *Navy Field Fixer* by Colin MacDonald (2006–2007).

This repository only hosts the downloads.

## Download

Get the latest version from **[Releases](https://github.com/paulkokos/NF-FIXER-releases/releases/latest)**:

- **`NF-FIXER-Setup-<version>.exe`** (recommended): finds your Navy Field folder by itself, adds Start-menu and optional desktop shortcuts, sets the fixer to run as administrator, and can be removed from *Settings → Apps → Installed apps*. Your settings are kept when you upgrade or uninstall.
- **`NF-FIXER-v<version>.zip`**: to install by hand. Unzip into your FleetMission folder, next to `Start Game.exe`, then set `NF-FIXER.exe` to *Run as administrator* (Properties → Compatibility).

After that, the **Check for updates** button in the fixer installs new versions for you.

> **Windows protected your PC?** The installer isn't code-signed, so SmartScreen may warn you the first time. Click **More info → Run anyway**.

## Requirements

- Windows 10 or 11 (.NET Framework 4.6.1 or later is included)
- [Visual C++ 2015–2022 Redistributable (x86)](https://aka.ms/vs/17/release/vc_redist.x86.exe)
- Navy Field / FleetMission installed (usually `C:\Program Files (x86)\FleetMission`)

## Good to know

- **GameGuard:** NF-FIXER only reads information (window state, frame events, memory use, the Windows crash log). It never sends input to the game and never modifies game files.
- **`dsound.dll`** (in-game music muting) is optional and **off by default**. It is loaded into the game process, and GameGuard may flag it. Use it at your own risk.
- **"Anti Cheat system initialise failed… close conflicting programs":** GameGuard found a program it doesn't allow, usually one that takes over the keyboard or mouse, such as Logi Options+, Input Director, macro or remote-desktop tools. Quit them from the system tray, end any leftover `NavyField` in Task Manager, and start the game again.

## License

[Creative Commons Attribution-NonCommercial-ShareAlike 2.5](https://creativecommons.org/licenses/by-nc-sa/2.5/), the same as the original. See [LICENSE](LICENSE).
Original NF-Fixer and DirectSound proxy © 2006–2007 Colin MacDonald. Icons courtesy of Big Boomer.

Navy Field and FleetMission are trademarks of their respective owners. This project is not affiliated with or endorsed by them.
