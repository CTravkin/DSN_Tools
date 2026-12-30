# MSStore EXE Launcher

**English** · [Русский](README.ru.md) · [DSN Tools](../README.md)

Build a standalone EXE for a packaged Windows app. Use it in programs that accept an executable path but cannot open `shell:AppsFolder` entries.

## Features

| Launcher | What happens when it runs |
|---|---|
| Packaged app | Windows Shell opens the app by its registered application user model ID (AUMID) |
| Desktop window | The launcher activates the first matching window or starts the program |
| Notification area | If there is no window, the launcher invokes a command from the tray icon menu. If there is no icon either, it starts the program |

## System requirements

Windows 10 or 11. Building requires Windows PowerShell 5.1 and the .NET Framework C# compiler in `%WINDIR%\Microsoft.NET\Framework64\v4.0.30319` or `Framework\v4.0.30319`. A custom icon requires an existing `.ico` file.

## Usage

Each build produces one EXE. Launch settings are readable in the binary, so keep secrets out of them. Overwriting an existing file requires `-Force`.

### Packaged app

Run `Get-StartApps` in `MSStore_EXE_Launcher`. Use the exact AUMID for `-AppId` and choose an output path. Omit `-IconPath` to use the default icon.

```powershell
Get-StartApps
.\Build-Launcher.ps1 `
  -AppId 'Example.Package_123!App' `
  -OutputPath "$env:USERPROFILE\Desktop\Example.exe" `
  -IconPath 'C:\Path\Example.ico'
```

An exact, unique registered name also works with `-AppName`. Run the generated EXE with `--print-aumid` to check the ID without opening the app.

```powershell
.\Build-Launcher.ps1 -AppName 'Exact registered name' -OutputPath '.\Example.exe'
```

### Desktop and tray launchers

[Extras](Extras/) contains two builders for desktop programs. Both launchers print their settings with `--print-config`.

<details>
<summary>Activate an existing window</summary>

`WindowClass` and `WindowTitle` are optional filters. Use `-IncludeHiddenWindow` to include hidden windows.

```powershell
.\Extras\Desktop_EXE_Launcher\Build-DesktopLauncher.ps1 `
  -TargetPath '%LOCALAPPDATA%\Example\Example.exe' `
  -ProcessName 'Example' `
  -WindowClass 'ExampleWindowClass' `
  -WindowTitle 'Example' `
  -Arguments '--profile default' `
  -OutputPath '.\Example Desktop.exe'
```

</details>

<details>
<summary>Invoke a tray menu command</summary>

Use the exact UI Automation names of the icon and menu item in the current UI language. The launcher searches only Windows notification areas, invokes the nearest matching menu item and restores the pointer position.

```powershell
.\Extras\Tray_EXE_Launcher\Build-TrayLauncher.ps1 `
  -TargetPath '%LOCALAPPDATA%\Example\Example.exe' `
  -ProcessName 'Example' `
  -TrayIconName 'Example' `
  -TrayMenuItemName 'Open' `
  -OutputPath '.\Example Tray.exe'
```

</details>

### Updates and removal

Rebuild the EXE to change its settings. Delete the file to remove it. The launcher keeps no separate state.

### Troubleshooting

Use `-AppId` if the name is ambiguous. The builder checks the AUMID format.

| EXE exit code | Meaning |
|---|---|
| `0` | Success. For a packaged app this confirms handoff to Windows Shell |
| `1` | Launch failed |
| `2` | Target missing (desktop and tray launchers) |
| `3` | Windows denied foreground activation |
| `4` | Tray action or subsequent activation failed. Check the UI Automation names |

## Development

### Verification

The tests build all three variants and check embedded settings and action selection. Opening a real installed app and interacting with a live tray icon require separate checks.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tests\Test-LauncherBuilders.ps1
```
