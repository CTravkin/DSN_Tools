# Windows Icon Recovery

**English** · [Русский](README.ru.md) · [DSN Tools](../README.md)

Save Windows folder and shortcut icon assignments in a manifest. Use it to find missing assignments, restore them and undo the changes.

## Features

The tool checks every target and icon source before writing. It restores missing assignments and Explorer attributes. If any target already uses a different icon, the entire restore stops before the first write.

## System requirements

Windows 10 or 11, Windows PowerShell 5.1, a writable backup directory and permission to modify the target folders, `desktop.ini`, `.lnk` and their attributes.

### Limitations

The tool checks that the icon file exists. Verify the resource index inside an EXE or DLL separately.

## Data

The [JSON manifest](examples/icon-manifest.example.json) records folder `IconResource` and shortcut `IconLocation` values. Provide at least one target and avoid duplicates. Paths must be absolute after environment variable expansion. Check for machine-specific paths before sharing a manifest.

Before restoring, the tool backs up affected files, their SHA-256 checksums and the original file and folder attributes.

## Usage

### Save and check assignments

From `Windows_Icon_Recovery`, choose a folder and shortcut with icons already assigned. Run the check again against the same manifest to get JSON results for each target. Exit code `0` means all assignments match, `1` indicates a difference or invalid input.

```powershell
.\Export-IconManifest.ps1 `
  -OutputPath .\icons.json `
  -Folder '%USERPROFILE%\Example' `
  -Shortcut '%USERPROFILE%\Desktop\Example.lnk'

.\Test-IconAssignments.ps1 -ManifestPath .\icons.json
```

### Restore and undo

Preview the plan with `-WhatIf`. In this mode, exit code `0` does not confirm a write.

```powershell
.\Restore-IconAssignments.ps1 `
  -ManifestPath .\icons.json `
  -BackupRoot "$env:USERPROFILE\Icon Recovery Backups" `
  -WhatIf
```

If the plan is correct, run the restore. Both restore and undo support `-Confirm`.

```powershell
.\Restore-IconAssignments.ps1 `
  -ManifestPath .\icons.json `
  -BackupRoot "$env:USERPROFILE\Icon Recovery Backups"
```

After applying changes, exit code `0` and `verified=true` confirm a successful restore. Code `2` indicates a conflict or missing target or icon source, and `1` signals an execution or verification error. A failure during the write triggers a rollback attempt. To undo a restore manually, use the backup path returned by the command.

```powershell
.\Undo-IconRecovery.ps1 -BackupPath 'C:\Path\To\Backup'
```

### Troubleshooting

- `IconConflict` — compare the manifest with the current icon. If the current icon is correct, update the manifest. To replace it, save the current assignment separately before clearing it manually. Undo cannot recover an assignment cleared before the restore.
- `AttributeMismatch` — restore reapplies Hidden/System to `desktop.ini` and ReadOnly to the folder.
- Reopen the folder if the icon looks stale. The tool notifies Explorer about individual changes without clearing its cache or restarting it.

## Development

### Verification

The isolated test covers export, comparison, backup, restore, undo and conflict handling.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tests\Test-IconRecovery.ps1
```
