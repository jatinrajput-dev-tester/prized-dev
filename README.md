# Prized Dev — 24/7 box + SSH on your own domain

Complete setup notes for running a **prized.dev** cloud box (`gooseberry`) as a 24/7 machine,
reachable over SSH through a custom domain, on the free credit.

- Live box: `gooseberry` — Micro (`t3a.medium`) · 2 vCPU / 4 GB RAM / 80 GB disk · eu-central-1 · Ubuntu 24.04
- SSH: `ssh -p 22 gooseberry@ssh1.zerion.us.ci` (password in `ACCESS.md`, private)
- 24/7: `prized exec gooseberry --detach --keep-awake -- sleep infinity`
- Account: Prized workspace (`iamsub045@gmail.com`), `$30` free credit

---

## 1. Account + API key

1. Sign up at <https://prized.dev/sign-in> — email code, no card, `$30` free credit.
2. Dashboard → **Workspace → API keys** → create key (**Full access**) → copy `dcp_…`.

The key doubles as `PRIZED_API_KEY` for the API and for `prized login --token-stdin`.
It expires after 180 days of no use (ours: valid until 2027-12-22).

## 2. Install the CLI

```bash
curl -fsSL https://prized.dev/install.sh | sh
prized --version        # e.g. v0.21.18
```

Binary lands in `/usr/local/bin/prized` (or `~/.local/bin/prized`). No Node.js needed — native Go binary.

## 3. Log in

Browser flow:

```bash
prized login
```

Headless / remote machine (what we use):

```bash
printf '%s' 'dcp_…' | prized login --token-stdin
```

Output: `✓ signed in as iamsub045@gmail.com` and `✓ <box> connected`.

> Wrong key format: `whsec_…` is a webhook secret — the CLI wants one starting with `dcp_`.

## 4. Create the box

```bash
prized box new gooseberry --size Micro
prized box ls
prized box info gooseberry --json
```

Sizes (free credit runs one box, Nano–Small; bigger sizes need a plan):

| Size | Specs | Disk | Awake | Plan for 24/7 |
|---|---|---|---|---|
| Nano | 2 vCPU / 2 GB | 40 GB | $0.014/hr | $10/mo |
| **Micro** | **2 vCPU / 4 GB** | **80 GB** | **$0.034/hr** | **$25/mo** |
| Extra Small | 2 vCPU / 8 GB | 150 GB | $0.068/hr | $50/mo |
| Small | 4 vCPU / 16 GB | 300 GB | $0.137/hr | $100/mo |
| Medium | 8 vCPU / 32 GB | 500 GB | $0.342/hr | $250/mo |
| Large | 16 vCPU / 64 GB | 1 TB | $0.685/hr | $500/mo |
| Extra Large | 32 vCPU / 128 GB | 2 TB | $1.370/hr | $1000/mo |

`$30` free credit at Micro awake rate (`$0.034/hr` = `$0.816/day`) ≈ **36 days** of continuous 24/7.

## 5. SSH — four ways in

The box has **no public SSH port**. Nothing listens on the internet. Every path goes outbound
from the box through Prized's control plane (`api.prized.dev`) or the phone-access relay.

### 5a. Prized CLI (recommended)

```bash
prized ssh gooseberry                 # persistent tmux session "main"
prized ssh gooseberry --raw           # plain shell, no tmux
prized ssh gooseberry -- CMD          # one command, exit code mirrored
prized ssh gooseberry --ls            # list sessions
prized ssh gooseberry --kill SESSION
```

Wakes a suspended box on connect. `prized mosh gooseberry` for flaky links.

### 5b. Plain `ssh` alias (ProxyCommand)

`prized setup` / `prized init` writes `~/.ssh/config.d/prized` (included from `~/.ssh/config`):

```
Host gooseberry
    ProxyCommand prized --box gooseberry _stdio --managed gooseberry 22
```

OpenSSH spawns `prized` as its stdio pipe instead of opening a socket. `prized` authenticates to
the control plane with the `dcp_` key and bridges through the box's WireGuard tunnel
(`wg0` udp/51820, WebSocket-over-443 fallback `doppel-wsgw`) to `sshd` on port 22.
Then `ssh gooseberry`, VS Code Remote-SSH, `scp`, `rsync`, `git` all work by name.

### 5c. Phone-access relay — any SSH client, no CLI needed

Dashboard → box → **Settings → Phone access → Set up** → **Generate password** (shown once).

| Field | Value |
|---|---|
| Host | `ssh.prized.dev` |
| Port | `22` |
| Username | box name (`gooseberry`) |
| Password | the `dms_…` password shown once |

```bash
ssh -p 22 gooseberry@ssh.prized.dev
```

- One password per box. **Regenerate** replaces it, **Revoke** kills new logins at once.
- A paused box wakes on connect; if the client times out first, resume it in the dashboard.
- Host key: ED25519 (accept on first connect).
- Works with OpenSSH password auth, PuTTY, Termius, etc.
- Not available on a "restricted" box (safe for third parties).

### 5d. Your own domain (what `ssh1.zerion.us.ci` is)

The relay is just an SSH endpoint, so point a DNS CNAME at it:

```
ssh1.zerion.us.ci   CNAME   ssh.prized.dev      (DNS only, grey cloud — not proxied)
```

Then the phone-access password works on your domain:

```bash
ssh -p 22 gooseberry@ssh1.zerion.us.ci
```

Requires the phone-access password for that box (see `ACCESS.md`). Multiple CNAMEs can point at
`ssh.prized.dev`; the username picks the box.

> `ssh.zerion.cyou` is different: it's a Cloudflare Access application on the `zerion.cyou` zone
> (browser / `cloudflared access ssh` login), not the Prized phone relay.

### 5e. Own domain for HTTP services (Cloudflare Tunnel)

Same pattern used on `xdev`:

1. Domain on Cloudflare (e.g. `zerion.us.ci`, NS: `maxim.ns.cloudflare.com`, `teagan.ns.cloudflare.com`).
2. Zero Trust → **Networks → Tunnels → Create tunnel** (`zerion-prod`), copy connector token.
3. On the box: install `cloudflared`, `sudo cloudflared service install <TOKEN>`.
4. Add **Public Hostname** route: `panel.zerion.us.ci` → `http://localhost:80`
   (repeat per service; `http://` for local HTTP).
5. Verify: `curl -I https://panel.zerion.us.ci` → 200.

The box needs no public IP — `cloudflared` dials out. (Prized's own equivalent for quick sharing is
`prized ports share 3000` → `https://<box>-3000-<id>.p.prized.dev/`, members only.)

## 6. Make it 24/7

### The pause rule (read this)

- On a **plan ($10/mo+) or after any top-up**: auto-pause is off by default; the box runs as set.
- On the **free credit alone**: the box pauses after **30 minutes idle**, even with auto-pause off,
  never in its first hour. `prized box auto-pause BOX off` is saved but the 30m cap still applies.

### What counts as "not idle"

Counts as use: terminal activity, a running `prized prompt`, `prized exec` / `prized cp`, and
sustained CPU or network.

Does **not** count: an idle shell prompt, or a bot/server just waiting for messages
(except Hermes Agent / OpenClaw gateways, which keep the box up).

### The free-credit 24/7 trick — detached keep-awake

```bash
prized exec gooseberry --detach --keep-awake -- sleep infinity
```

`--keep-awake` = "keep the box from auto-pausing until it exits". The detached process is the
leash: while it runs, the box stays awake and the 30m idle cap never fires.

Watch it:

```bash
prized exec --ps
prized exec gooseberry --status p_c13d60f56458
prized exec gooseberry --logs p_c13d60f56458
prized exec gooseberry --kill p_c13d60f56458      # stop keep-awake (box can then sleep)
```

Gotcha: the exec command string is passed to a shell. A quoted compound command like
`bash -c 'while :; do sleep 300; done'` arrives split (`sh: Syntax error: "do" unexpected`).
Use one simple argv: `sleep infinity`, or wrap properly:
`prized exec gooseberry --detach --keep-awake -- "bash -c 'while :; do sleep 300; done'"`.

### Also set auto-pause off (persists; matters on paid plans / after top-up)

```bash
prized box auto-pause gooseberry off
prized box info gooseberry --json | grep -E 'autoPauseMin|pauseAt'
```

### Wakers (if it does pause)

`prized ssh`, `prized up`, `prized exec`, `prized agents run`, the dashboard, or a member
opening a port link. Plain `ssh` wakes a self-paused box a few times a day at most.
No pause deadline (`pauseAt: null`); otherwise `prized box extend gooseberry --no-deadline`.

### Paid 24/7 (optional, removes the free-credit cap)

Plan from $10/mo (or `prized topup`) → `prized box auto-pause gooseberry off` → box runs as set.

## 7. Clean out preinstalled coding agents (done on gooseberry)

A fresh box ships with Claude Code + Codex preinstalled (~1 GB). Purge:

```bash
# as the login user (iam)
rm -f  ~/.local/bin/claude ~/.local/bin/codex
rm -rf ~/.codex ~/.local/share/claude ~/.claude ~/.claude.json \
       ~/.cache/claude* ~/.cache/codex* ~/.local/state/claude ~/.config/claude*

# doppel user copies + updater
sudo rm -f  /usr/local/sbin/prized-codex-update
sudo rm -rf /home/doppel/.claude /home/doppel/.claude.json /home/doppel/.codex \
            /home/doppel/.cache/claude /home/doppel/.local/state/claude \
            /home/doppel/.local/bin/claude /home/doppel/.local/bin/codex
```

Leave Prized's own infra alone (that's the tunnel/agent):
`prized-agent.service`, `prized-secretsd.service` / `doppel-secretsd`,
`doppel-mini-agent`, `doppel-wsgw`, `doppel-wg0`, `prized-storage`, `prized-memory-guard`.

Verify clean:

```bash
find ~ /home/doppel /usr/local -maxdepth 4 \
  \( -iname '*claude*' -o -iname '*codex*' -o -iname '*opencode*' \) 2>/dev/null
```

## 8. Base box state — gooseberry (2026-12-28)

| | |
|---|---|
| Hostname | `gooseberry` |
| Box ID | `520d6d3f-64a5-48ab-b1df-75bd846000b7` |
| Size | Micro (`t3a.medium`) — 2 vCPU / 3.8 GB RAM / 80 GB disk |
| Region | eu-central-1 |
| Login user | `iam` (passwordless `sudo`, docker available) |
| OS | Ubuntu 24.04.5 LTS, kernel `7.0.0-1015-aws` |
| Agents | Claude Code + Codex purged |
| auto-pause | off (saved) |
| keep-awake | `p_c13d60f56458` — `sleep infinity` — running |
| SSH | `ssh -p 22 gooseberry@ssh1.zerion.us.ci` |

## 9. Quick reference

```bash
# connect
prized ssh gooseberry
ssh -p 22 gooseberry@ssh1.zerion.us.ci

# 24/7
prized exec gooseberry --detach --keep-awake -- sleep infinity
prized box auto-pause gooseberry off
prized exec --ps

# state
prized status
prized box info gooseberry --json
prized exec gooseberry -- 'uptime; free -h; df -h /'
```
