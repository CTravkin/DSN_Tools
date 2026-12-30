# Windows Audio Profile

**English** · [Русский](README.ru.md) · [DSN Tools](../README.md)

Windows Audio Profile saves playback and recording settings in one file. Use it to restore familiar device names, volume levels and default device preferences after a change to Windows.

## Features

- Export active, disabled and disconnected devices.
- Set names, icons, visibility, volume, mute and shared-mode format.
- Rank default devices for the Console, Multimedia and Communications roles.
- Match devices after Windows registers them again, preview changes and undo them.

## System requirements

Windows 10 or 11 x64 and 64-bit Windows PowerShell 5.1. No external modules or .NET SDK are required. Icon files and resources must be available locally.

### Compatibility

The profile was tested on Windows 11 25H2 (build 26200.9550). Device priorities and properties can behave differently on other builds or with different drivers.

Windows 11 24H2 introduced `StableId`. Some devices do not expose it. Check device matches and preview changes again after a hardware, driver or Windows build change.

### Limitations

The profile covers registered Windows audio endpoints. Drivers, Bluetooth pairing, PnP state, per-channel levels, Microphone Boost and driver effects are outside its scope.

## Data

The JSON profile is bound to a Windows installation by a SHA-256 hash of `MachineGuid`. Omitted settings are left unchanged.

| Field | Purpose |
|---|---|
| `target` | Original Windows installation |
| `devices[].match` | Device identifiers generated during export |
| `devices[].settings` | Properties managed by the profile |
| `priority` | Devices from least to most preferred |

<details>
<summary>How device matching works</summary>

1. Exact endpoint ID and exported fingerprint.
2. Exact case-sensitive `StableId` when available.
3. At least two matching legacy identifiers such as Container ID, Device Instance ID or Hardware ID.

Display names never identify devices. Ambiguity stops matching. Set `required: false` to treat a missing device as a warning. `-IgnoreMachineBinding` allows a transfer between installations while preserving all device checks.

</details>

## Usage

### Setup

From `Windows_Audio_Profile`, export a profile on the target computer and keep an untouched copy. Edit only `settings`, `required`, profile metadata and `priority`. The repository example uses fictional identifiers.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Export-AudioProfile.ps1 `
  -OutputPath .\my-audio-profile.json
```

### Common tasks

Validate device matches and preview changes without modifying Windows settings.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-AudioProfile.ps1 `
  -ProfilePath .\my-audio-profile.json

powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Apply-AudioProfile.ps1 `
  -ProfilePath .\my-audio-profile.json -WhatIf
```

On failure after backup, `Strict` attempts to restore the original settings. With `-Json`, check `rolledBack` and `errors` for the outcome. `BestEffort` keeps independent changes that succeeded. Apply and Undo request elevation only when changes are needed.

> [!IMPORTANT]
> The scripts are unsigned. Review the local copy before accepting UAC. Priority changes temporarily use SYSTEM and TrustedInstaller privileges.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Apply-AudioProfile.ps1 `
  -ProfilePath .\my-audio-profile.json -ApplyMode Strict
```

Before writing, Apply checks that the changes are reversible and saves `state.json` under `Backups/<timestamp>-<id>` by default. Use the backup path reported by Apply to undo the change.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Undo-AudioProfile.ps1 `
  -BackupPath .\Backups\20260927-120000-1234abcd
```

Use `-Json` for machine-readable output. Exit codes are `0` for success, `1` for failure and `2` for a partial `BestEffort` result.

### Troubleshooting

- A Bluetooth device may need to be connected for volume changes. A fixed `0 dB..0 dB` range has no meaningful percentage control.
- A driver can reject or reset the format on reconnect, including with alternative A2DP drivers.
- Reopen the sound control panel if names or icons look stale.

## Development

### Stack

The Core Audio interop code compiles from C# at runtime. Priority updates clean up the temporary scheduled task and staging directory and reverse any temporary service start.

### Verification

The standard suite runs without elevation and leaves the audio settings unchanged.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Tests\Test-WindowsAudioProfile.ps1
```

Run `Tests\Test-ElevatedApply.ps1` in elevated Windows PowerShell only where temporary device name and priority changes are acceptable. It restores settings and checks cleanup.

## Links

- [Example profile](audio-profile.example.json)
- [Profile schema](audio-profile.schema.json)
- [Microsoft · PKEY_AudioEndpoint_StableId](https://learn.microsoft.com/en-us/windows/win32/coreaudio/pkey-audioendpoint-stableid)
