# Syncthing ACL Refresh

**English** · [Русский](README.ru.md) · [DSN Tools](../README.md)

Grant local users access to files included by Syncthing. When ignore rules change, the tool removes only the POSIX ACL entries it manages from excluded files.

## Features

- Reconcile only approved folders whose IDs and paths match Syncthing exactly.
- Make a directory or a whole tree read-only for selected users while preserving other users’ effective permissions.
- Reconcile permissions on a timer and revoke recorded grants before removal.

## System requirements

Linux, Python 3.10 or later, systemd, `getfacl`, `setfacl` and existing local accounts. The tool runs as root. Syncthing must expose its GUI over HTTPS on a loopback IP with a root-controlled copy of the GUI certificate.

### Limitations

- Objects moved out of a managed folder may retain ACLs. Hard links to the same inode share permissions even outside the folder.
- Ownership and unrelated default ACLs remain in effect. Special files receive no managed grants.
- Nested negated patterns can require `r-x` access to list directories throughout the tree. This does not grant access to excluded file contents.

New files can inherit access from their parent directory until the next pass, even when Syncthing ignores them. Keep secrets outside managed trees.

The ACL mask appears in the group bits reported by `stat`. Granting read access to a `0600` file typically changes its reported mode to `0640`.

> [!WARNING]
> OpenSSH and other programs may reject a private file after this mode change. Use a separate export for backups that must preserve the original mode bits.

## Installation

Install the script, templates, service and timer from `Syncthing_ACL_Refresh`. Replace `/path/to/syncthing-https-cert.pem` with the verified Syncthing certificate path. Preserve the configuration and state database on upgrades.

<details>
<summary>Install the executable, templates and systemd units</summary>

```sh
sudo install -m 0755 syncthing-acl-refresh /usr/local/sbin/syncthing-acl-refresh
sudo install -d -m 0700 /etc/syncthing-acl-refresh /var/lib/syncthing-acl-refresh
sudo install -m 0600 syncthing-acl-refresh.env.example /etc/syncthing-acl-refresh/syncthing-acl-refresh.env
sudo install -m 0600 folders.conf.example /etc/syncthing-acl-refresh/folders.conf
sudo install -m 0600 /path/to/syncthing-https-cert.pem /etc/syncthing-acl-refresh/https-cert.pem
sudo install -m 0644 syncthing-acl-refresh.service /etc/systemd/system/syncthing-acl-refresh.service
sudo install -m 0644 syncthing-acl-refresh.timer /etc/systemd/system/syncthing-acl-refresh.timer
```

</details>

## Deployment

1. Set a comma-separated `ACL_USERS` list in `/etc/syncthing-acl-refresh/syncthing-acl-refresh.env`. See the [template](syncthing-acl-refresh.env.example) for other settings.
2. Enter one `folder-id=/absolute/path` pair per line in the [folder allowlist](folders.conf.example). The installed `/etc/syncthing-acl-refresh/folders.conf` must be owned by root and must not be writable by group or others.
3. Check every pair against Syncthing. Paths must not overlap, contain symlinks or point to `/`. Unlisted folders are skipped.

<details>
<summary>Environment settings and read-only rules</summary>

| Variable | Required | Default | Purpose |
|---|---:|---|---|
| `ACL_USERS` | yes | — | Comma-separated accounts whose named ACL entries are managed |
| `SYNCTHING_USER` | no | `syncthing` | Account whose Syncthing configuration is read |
| `SYNCTHING_CONFIG` | no | discovered from that account | Absolute `config.xml` path |
| `STATE_PATH` | no | `/var/lib/syncthing-acl-refresh/state.sqlite3` | Reconciliation and revocation state |
| `TLS_CERTIFICATE` | no | `/etc/syncthing-acl-refresh/https-cert.pem` | Pinned GUI certificate |
| `FOLDER_ALLOWLIST` | no | `/etc/syncthing-acl-refresh/folders.conf` | Root-controlled folder allowlist |
| `ACL_READONLY_DIRECTORIES` | no | empty | Comma-separated absolute directories that receive read/search access without write |
| `ACL_READONLY_TREES` | no | empty | Comma-separated absolute subtrees with read-only managed access |

Command-line options take precedence. Pass `--env-file` for direct execution. The systemd service loads the file automatically.

`ACL_READONLY_DIRECTORIES` (`--readonly-directories`) selects existing directories inside approved folders. Only the directory itself gets `r-x` for managed users and an access mask without write. Descendants and default inheritance keep their normal policy. A conflicting unrelated writer blocks the change. List changes take effect without `--force`.

`ACL_READONLY_TREES` (`--readonly-trees`) includes eligible descendants. Files get `r--`, directories and managed default entries get `r-x`. The mask retains write when unrelated users need it. Ignore and traversal rules take priority over both modes. Tree rules override directory rules.

The tool checks owner permissions before writing and leaves them intact. Both read-only modes reject UID 0 and writable managed owners. Mask changes cannot widen unrelated users’ effective permissions.

</details>

Run the first pass manually. Exit code `0` means success and `1` indicates at least one failed path.

> [!IMPORTANT]
> `--force` bypasses the metadata cache and applies ACL changes immediately across all approved folders. Review the complete folder and user lists before running it.

```sh
sudo /usr/local/sbin/syncthing-acl-refresh \
  --env-file /etc/syncthing-acl-refresh/syncthing-acl-refresh.env \
  --force
```

Enable the timer after reconciliation succeeds. It runs the service every 15 minutes. New objects inherit default ACLs between runs.

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now syncthing-acl-refresh.timer
sudo journalctl -u syncthing-acl-refresh.service
```

## Data

`STATE_PATH` holds the SQLite cache and the records needed to revoke grants. Reconciliation reads ignore rules from the Syncthing API. Incomplete or inconsistent responses stop it before changes. Empty policies are valid, including comment-only include files. Effective rules require a nonempty `expanded` list.

## Usage

### Updates and removal

Older state is migrated using the current `ACL_USERS`. If the user list is also changing, revoke grants under the old configuration first. A downgrade requires a matching database snapshot. Run one pass with `--force` when upgrading from execute-only traversal.

Before removing a folder or uninstalling the tool, stop the timer, wait for any active pass to finish and revoke **all** recorded grants. If folders remain, reconcile the revised list and re-enable the timer.

```sh
sudo systemctl disable --now syncthing-acl-refresh.timer
sudo /usr/local/sbin/syncthing-acl-refresh \
  --env-file /etc/syncthing-acl-refresh/syncthing-acl-refresh.env \
  --revoke-all
```

If revocation returns `1`, keep the database and investigate unresolved paths before removal. A tool-created default ACL is removed in full only if its owner, group, other and mask entries match the last recorded policy and there are no unrelated named entries. Administrator changes and entries with an uncertain mask are preserved.

### Troubleshooting

Files created with restrictive permissions or changed by another service may regain read access on the next pass.

## Development

### Verification

Isolated integration tests require root, two existing non-root accounts, a third local account, `getfacl`, `setfacl`, `runuser` and `openssl`. The third account is selected automatically and receives no access.

```sh
sudo ACL_TEST_USERS=nobody,daemon python3 -m unittest discover -s tests -v
```
