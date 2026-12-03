<p align="center">
  <img src="docs/logo.png" width="96" alt="">
</p>

<h1 align="center">Wagnet</h1>

<p align="center">Window layout tool for Windows 11</p>

<p align="center">
  <a href="https://github.com/morphifacto/wagnet/releases/latest/download/WagnetSetup.exe"><img src="https://img.shields.io/badge/%E2%AC%87%20%20Download-Windows%2011%20%C2%B7%20x64-3B82F6?style=for-the-badge&labelColor=20242C" height="42" alt="Download for Windows 11 (x64)"></a>
</p>

<p align="center">
  <sub>WagnetSetup.exe · about 1.5 MB · <a href="https://github.com/morphifacto/wagnet/releases">Release notes</a> · <a href="README.ko.md">한국어</a></sub>
</p>

<p align="center">
  <img src="docs/en/popup.png" width="420" alt="The grid popup with two cells selected">
</p>

## How it works

1. Select the window you want to move.
2. Press <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>Win</kbd> <kbd>Space</kbd>. A grid appears at the cursor.
3. Drag across cells, or click two cells. The window moves there.

Dragging a window's border or title bar also snaps it to the grid. In Settings, choose whether it snaps cell by cell while you drag or when you release it. Hold <kbd>Ctrl</kbd>+<kbd>Shift</kbd> to grab a window anywhere: drag with the left button to snap it to the grid, or with the right button to move it freely. You can change the shortcut in Settings.

## Features

- A grid for each display, sized to its resolution
- The grid popup shows all your displays, arranged and scaled like the real ones
- Magnet, spring or instant motion
- Original size: puts a window back to the size it had before Wagnet resized it
- Keep size: windows of the apps you choose only move, never resize
- Turns off Windows Snap while Wagnet runs, so the two don't compete
- Light and dark themes that follow your Windows accent color
- 10 languages: English, 한국어, 日本語, 简体中文, 繁體中文, Español, Deutsch, Français, Português (Brasil), Русский
- Automatic updates

<p align="center">
  <img src="docs/en/welcome.png" width="360" alt="First-run screen">
  &nbsp;
  <img src="docs/en/settings.png" width="430" alt="Settings, Motion page">
</p>

## Install

1. [Download WagnetSetup.exe](https://github.com/morphifacto/wagnet/releases/latest/download/WagnetSetup.exe) and run it.
2. The installer isn't code-signed yet, so Windows may show "Windows protected your PC". Select **More info**, then **Run anyway**.
3. If the .NET 10 Desktop Runtime is missing, the installer downloads it from Microsoft.

Requires Windows 11, 64-bit (x64).

To uninstall, go to Settings > Apps > Installed apps > Wagnet > Uninstall, or run the installer again.

<p align="center">
  <img src="docs/en/setup.png" width="420" alt="Installer">
</p>

## Privacy

Wagnet doesn't collect or send personal data. Your settings (`wagnet.toml`) and diagnostic log (`wagnet.log`) stay on your PC. Once a day, Wagnet checks this repository for a new version. You can turn this off in Settings > General > Updates. Updates are installed only after their signature and checksum are verified.

## License

Free to use under the [license agreement](LICENSE.txt). The source code isn't public. This repository hosts the installer.

<br>

<p align="center"><sub>© 2026 <a href="https://morphifacto.com">morphifacto</a></sub></p>
