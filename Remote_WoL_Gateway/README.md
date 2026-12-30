# Remote WoL Gateway

**English** · [Русский](README.ru.md) · [DSN Tools](../README.md)

Remote WoL Gateway exposes an HTTP API to check and wake one computer. The gateway sends a Wake-on-LAN packet on its own network or through a dedicated SSH sender.

## Features

The gateway checks reachability over ICMP or TCP. It skips the wake packet if the computer already responds. Status queries remain available during a wake operation, but a second wake request is rejected.

## System requirements

- Linux, Python 3.10 or later and systemd. The target computer must support Wake-on-LAN.
- Local delivery requires access to the IPv4 broadcast address. ICMP checks require `/usr/bin/ping`.
- SSH delivery requires `/usr/bin/ssh`, a dedicated key, a pinned `known_hosts` file and the [sender script](remote-wol-sender) on the target network.

## Installation

Run the initial installation from `Remote_WoL_Gateway`. Preserve the existing configuration file on upgrades.

```sh
sudo useradd --system --home-dir /nonexistent --shell /usr/sbin/nologin remote-wol-gateway
sudo install -m 0755 remote-wol-gateway /usr/local/sbin/remote-wol-gateway
sudo install -d -o remote-wol-gateway -g remote-wol-gateway -m 0700 /etc/remote-wol-gateway
sudo install -m 0600 remote-wol-gateway.env.example /etc/remote-wol-gateway/remote-wol-gateway.env
sudo install -m 0644 remote-wol-gateway.service /etc/systemd/system/remote-wol-gateway.service
```

## Deployment

Set a unique `WOL_TOKEN` of at least 32 printable ASCII characters without spaces, `WOL_TARGET_IP` and `WOL_TARGET_MAC` in `/etc/remote-wol-gateway/remote-wol-gateway.env`. Generate a token with `openssl rand -hex 32`. The gateway listens on `127.0.0.1:18080` and uses ping by default. Enable at least one probe.

> [!WARNING]
> The gateway uses plain HTTP with a bearer token. Keep the listener on loopback (`127.0.0.1`) and use a trusted tunnel or HTTPS proxy for remote access.

<details>
<summary>Gateway and probe settings</summary>

[Configuration template](remote-wol-gateway.env.example)

| Variable | Required | Default | Purpose |
|---|---:|---|---|
| `WOL_TOKEN` | yes | — | Random token of at least 32 ASCII characters |
| `WOL_TARGET_IP` | yes | — | Target IPv4 probe address |
| `WOL_TARGET_MAC` | yes | — | Target MAC address |
| `WOL_TARGET_NAME` | no | `target` | Name returned by the API |
| `WOL_BIND` / `WOL_PORT` | no | `127.0.0.1` / `18080` | IPv4 listener |
| `WOL_WAIT_SECONDS` | no | `60` | Maximum post-send confirmation period |
| `WOL_PROBE_INTERVAL_SECONDS` | no | `2` | Delay between probes |
| `WOL_CHECK_PING` | no | `true` | Enable ICMP probing |
| `WOL_CHECK_PORTS` | no | empty | Comma-separated TCP ports |
| `WOL_SEND_MODE` | no | `local` | `local` or `ssh` |
| `WOL_BROADCAST_IP` / `WOL_BROADCAST_PORT` | no | `255.255.255.255` / `9` | Local UDP destination |
| `WOL_SSH_HOST`, `WOL_SSH_USER` | SSH | — | Dedicated sender endpoint and account |
| `WOL_SSH_KEY`, `WOL_SSH_KNOWN_HOSTS` | SSH | — | Absolute local key and host-key files |
| `WOL_SSH_INTERFACE` | SSH | — | Interface used by the sender |
| `WOL_SSH_EXECUTABLE` | no | `/usr/local/sbin/remote-wol-sender` | Remote helper path |

</details>

<details>
<summary>Send packets over SSH</summary>

For `WOL_SEND_MODE=ssh`, place the private key and `known_hosts` in `/etc/remote-wol-gateway` with access restricted to the service account. Install the script on the sending host.

```sh
sudo install -m 0755 remote-wol-sender /usr/local/sbin/remote-wol-sender
```

Restrict the dedicated public key to this command in `authorized_keys`. Replace the placeholder with the actual public key.

```text
restrict,command="/usr/local/sbin/remote-wol-sender" ssh-ed25519 AAAA...
```

The account needs `/usr/sbin/ip` and permission to run `/usr/sbin/ether-wake` on the chosen interface. Call `remote-wol-sender --check <interface>` through the same SSH key to check the script, executable and interface without sending a packet.

</details>

Start the configured service and check the response to `GET /status`.

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now remote-wol-gateway.service
sudo journalctl -u remote-wol-gateway.service
```

## Data

The service returns JSON and keeps no persistent request database. The gateway does not log the authorization header or token.

### Data exchange

| Request | Result |
|---|---|
| `GET /status` | `200` with probe results. Read `online` to determine target availability |
| `POST /wol` | `200` target reachable, `202` sent but still waiting, `409` wake already in progress, `502` send failed |

Both requests require `Authorization: Bearer <token>`. Authentication failures return `401`, unknown paths `404` and unsupported route methods `405`.

## Usage

### Examples

Check status in Bash with a hidden token prompt.

```bash
read -rsp 'WoL token: ' WOL_TOKEN
echo
printf 'Authorization: Bearer %s\n' "$WOL_TOKEN" | curl -H @- http://127.0.0.1:18080/status
```

To wake the target, send a separate request from the same shell. For a status check only, clear the variable with `unset WOL_TOKEN`.

```bash
printf 'Authorization: Bearer %s\n' "$WOL_TOKEN" | curl -X POST -H @- http://127.0.0.1:18080/wol
unset WOL_TOKEN
```

### Updates and removal

Disable and stop the service before removing its systemd unit, executable, configuration directory and key entry on the sender.

### Troubleshooting

A `202` response means the wait expired. Check `GET /status` again. If ICMP is blocked, set `WOL_CHECK_PORTS` to a reachable TCP port. Even a successful probe cannot establish that all services are ready.

## Development

### Verification

```sh
python3 -m unittest discover -s tests -v
```
