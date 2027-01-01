<div align="center">

<img src="docs/assets/logo.svg" width="128" alt="">

# sc2k_win95-installer

Installs the Windows 95 version of SimCity 2000: Special Edition on Windows 10
and 11 from an ISO of the original CD.

</div>

![The installer in a Windows Terminal tab, asking for a company name](docs/assets/screenshot.png)

## Quick start

1. Download [sc2k_install.zip](https://github.com/Mahir007/sc2k_win95-installer/releases/latest/download/sc2k_install.zip)
   from the latest release and extract `sc2k_install.ps1` from it.
2. Right-click it, choose Properties, check Unblock in the Security section and
   click OK.
3. Right-click it again and choose Run with PowerShell. Accept the administrator
   prompt.
4. Select your SimCity 2000 Special Edition ISO.
5. Type a mayor and company name, or press Enter to keep the defaults. Press
   any key once SC2000X says it has finished.

Launch the game from Start Menu > Maxis > SimCity 2000, or from the desktop
shortcut if you chose to create one.

## Requirements

- 64-bit Windows 10 or 11
- Windows PowerShell 5.1
- .NET Framework 4.8

PowerShell 5.1 and .NET Framework 4.8 come with Windows 11, and with Windows 10
from version 1903.

> [!NOTE]
> Windows 7 SP1 and 8.1 aren't officially supported, but the script also runs on
> the 64-bit versions once
> [PowerShell 5.1](https://www.microsoft.com/en-us/download/details.aspx?id=54616)
> and [.NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)
> are installed.

## Usage

From a PowerShell or Command Prompt window:

```
powershell -ExecutionPolicy Bypass -File .\sc2k_install.ps1 [-Iso <path>] [-Reinstall]
powershell -ExecutionPolicy Bypass -File .\sc2k_install.ps1 -Uninstall
```

| Parameter | |
| --- | --- |
| `-Iso <path>` | Use this ISO instead of opening a file picker |
| `-Reinstall` | Reinstall without asking, if already installed |
| `-Uninstall` | Uninstall |
| `-Version` | Show the version |

`Get-Help .\sc2k_install.ps1` or `-?` shows the same help.

Running the script on a machine where the game is already installed asks
whether to reinstall or uninstall. You can also uninstall from the Start Menu
or from Settings > Apps.

Before a reinstall or uninstall removes the game, the script offers to back up
cities you saved in the install folder to a zip in Documents. Cities that
ship with the game are left out unless you saved over them.

## What it does

- Extracts the game from the ISO to
  `%LOCALAPPDATA%\Programs\SimCity 2000 Special Edition`. It downloads
  [lessmsi](https://github.com/activescott/lessmsi) and
  [7-Zip](https://github.com/ip7z/7zip) to a temporary folder to do this.
- Creates `C:\DATA` as a hidden link to the game's `DATA` folder. The game
  only plays its intro movies from there. This is why the script needs
  administrator rights.
- Patches the game with SC2000X and sets it to run in 256-colour mode.
- Adds [SC2KRepainter](https://github.com/Guspaz/SC2KRepainter), which
  restores palette animation. The shortcuts start it
  alongside the game.
- Creates Start Menu shortcuts in a Maxis folder for the game, the Urban
  Renewal Kit and the uninstaller, and optionally a desktop shortcut.
- Registers `.sc2` cities, `.scn` scenarios and `.mif` tile sets to open in
  the game or the Urban Renewal Kit, as the original installer does.

## Troubleshooting

### "Running scripts is disabled on this system"

Run the script with the command under [Usage](#usage), which bypasses the
execution policy for that run only.

### C:\DATA already exists

The script offers to rename it to `C:\DATA.old`, and renames it back when you
uninstall. If you skip this step the game works, but the intro movies don't
play.

### "The ISO doesn't look like SimCity 2000 Special Edition"

The ISO has no `WIN95\SC2K`, `WIN95\GOODIES` or `DATA` folder. It is probably
not the Special Edition CD.

## Credits

- [SC2000X](https://github.com/alekasm/SC2000X) by Aleksander Krimsky
  (alekasm), which patches the game to run on modern Windows. Its
  repository no longer exists. This project downloads a copy of its last
  release kept in [vendor/SC2000X](vendor/SC2000X), which isn't covered by
  this project's license.
- [SC2KRepainter](https://github.com/Guspaz/SC2KRepainter) by Guspaz, which
  restores palette animation. This project downloads a copy of its last
  release kept in [vendor/SC2KRepainter](vendor/SC2KRepainter), in case its
  repository goes. It isn't covered by this project's license either.
- [lessmsi](https://github.com/activescott/lessmsi) and
  [7-Zip](https://github.com/ip7z/7zip), used to extract the ISO.

## License

GPL-3.0. See [LICENSE](LICENSE).
