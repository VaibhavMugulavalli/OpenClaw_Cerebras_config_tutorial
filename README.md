# OpenClaw + Cerebras (GPT‑OSS‑120B) — Zero → Hero Setup

This README is a **from-scratch** walkthrough for configuring **OpenClaw** with the **Cerebras Inference API** (example model: `cerebras/gpt-oss-120b`) and optionally attaching **Telegram**. It includes **all prerequisites**, common pitfalls, and “production-ish” startup + security hardening.

> **No personal data in this guide.** Replace placeholders like `YOUR_KEY_HERE` and `YOUR_BOT_TOKEN_HERE` with your own values.

---

## Table of Contents

* [0. What you’ll end up with](#0-what-youll-end-up-with)
* [1. Host prerequisites](#1-host-prerequisites)
* [2. Network + SSH hardening (recommended)](#2-network--ssh-hardening-recommended)
* [3. Install OpenClaw (fresh)](#3-install-openclaw-fresh)
* [4. First-run onboarding](#4-first-run-onboarding)
* [5. Configure Cerebras (securely)](#5-configure-cerebras-securely)
* [6. Confirm model selection](#6-confirm-model-selection)
* [7. Start chatting (CLI + GUI)](#7-start-chatting-cli--gui)
* [8. Telegram integration (and the auth pitfall fix)](#8-telegram-integration-and-the-auth-pitfall-fix)
* [9. Run OpenClaw on system startup (systemd)](#9-run-openclaw-on-system-startup-systemd)
* [10. Security posture for agent systems](#10-security-posture-for-agent-systems)
* [11. Troubleshooting (exact errors → exact fixes)](#11-troubleshooting-exact-errors--exact-fixes)

---

# 0. What you’ll end up with

By the end, you will have:

* ✅ OpenClaw installed and onboarded
* ✅ Cerebras API key loaded safely via `~/.openclaw/.env`
* ✅ Default model set to `cerebras/gpt-oss-120b`
* ✅ OpenClaw Gateway running reliably
* ✅ Access to the GUI dashboard
* ✅ (Optional) Telegram bot wired to OpenClaw
* ✅ (Optional) Auto-start at boot via systemd user service
* ✅ A hardened baseline: minimal privileges, locked-down secrets

---

# 1. Host prerequisites

This guide targets **Ubuntu/Debian**. If you’re on another distro, adapt package manager commands.

## 1.1 Confirm OS + user

```bash
cat /etc/os-release
whoami
```

## 1.2 Install baseline packages

These are safe, common prerequisites.

```bash
sudo apt update
sudo apt install -y \
  curl ca-certificates gnupg \
  git jq \
  unzip \
  build-essential
```

## 1.3 (Optional) Time sync + sanity

```bash
timedatectl status || true
```

---

# 2. Network + SSH hardening (recommended)

If you’re running a bot (especially Telegram) you should harden your host.

## 2.1 Firewall (UFW)

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

## 2.2 SSH server (only if you need it)

If you will **never** SSH into this machine, you can skip this entirely.

### Install OpenSSH server

```bash
sudo apt install -y openssh-server
```

### Start and enable

On Ubuntu/Debian the service is typically named `ssh`.

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh --no-pager
```

### Harden SSH config

Edit:

```bash
sudo nano /etc/ssh/sshd_config
```

Set/ensure:

```text
PasswordAuthentication no
PermitRootLogin no
MaxAuthTries 3
```

Restart:

```bash
sudo systemctl restart ssh
```

### Verify it’s listening

```bash
ss -tulpn | grep :22 || true
```

## 2.3 (Optional, recommended) Tailscale for private access

If you need remote access, prefer tailnet access over public SSH exposure.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh
tailscale status
```

If using Tailscale-only SSH:

```bash
sudo ufw deny 22/tcp
sudo ufw allow in on tailscale0
sudo ufw reload
```

---

# 3. Install OpenClaw (fresh)

## 3.1 Recommended install (official script)

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

## 3.2 Verify installation

```bash
openclaw --version
which openclaw
```

If `openclaw` is not found, restart your shell:

```bash
exec $SHELL -l
```

---

# 4. First-run onboarding

Onboarding creates the config directory and initial agent scaffolding.

```bash
openclaw onboard
```

Verify config directory exists:

```bash
ls -la ~/.openclaw
```

Typical structure (varies by version):

```text
~/.openclaw/
├── openclaw.json
├── agents/
├── logs/
├── state/
└── ...
```

If `~/.openclaw` does **not** exist after onboarding, run:

```bash
openclaw doctor
```

---

# 5. Configure Cerebras (securely)

## 5.1 Obtain a Cerebras API key

Create an API key from your Cerebras console. Keep it secret.

## 5.2 Store the key in OpenClaw’s `.env`

Do **not** paste API keys into Git-tracked files.

Create/edit:

```bash
nano ~/.openclaw/.env
```

Add:

```bash
CEREBRAS_API_KEY=YOUR_KEY_HERE
```

Lock permissions:

```bash
chmod 700 ~/.openclaw
chmod 600 ~/.openclaw/.env
```

## 5.3 Start/restart the Gateway (so it reads `.env`)

```bash
openclaw gateway restart || openclaw gateway start
```

## 5.4 Confirm OpenClaw sees the key

```bash
openclaw models status
```

You should see Cerebras listed as authenticated/available.

---

# 6. Confirm model selection

## 6.1 Set default model to GPT‑OSS‑120B

```bash
openclaw models set cerebras/gpt-oss-120b
```

## 6.2 Confirm active model

```bash
openclaw models status --plain
```

If you see an “allowlist” error, see Troubleshooting.

---

# 7. Start chatting (CLI + GUI)

## 7.1 Chat from the CLI (routing required)

Modern OpenClaw requires you to choose a target context.

### Option A — target a configured agent

List agents:

```bash
openclaw agents
```

Then send message to the agent (common default is `main`):

```bash
openclaw agent --agent main --message "Hello OpenClaw — confirm my active model."
```

### Option B — use an existing session id

```bash
openclaw sessions
openclaw agent --session-id <SESSION_ID> --message "Continue"
```

## 7.2 GUI (Dashboard / Control UI)

Ensure gateway is running:

```bash
openclaw gateway status
```

Open dashboard:

```bash
openclaw dashboard
```

If browser doesn’t open, use:

```text
http://127.0.0.1:18789
```

Inside the GUI you can:

* Manage agents
* Enable/disable skills
* Inspect sessions
* Review logs
* Configure models/providers

---

# 8. Telegram integration (and the auth pitfall fix)

## 8.1 Telegram prerequisites

You need:

* A Telegram bot token from **@BotFather** (keep secret)
* The chat(s) you want to allow (recommended: allowlist)

## 8.2 Bind Telegram in OpenClaw

OpenClaw versions differ here; prefer the GUI if available:

1. Open dashboard (`openclaw dashboard`)
2. Go to **Integrations → Telegram** (or similar)
3. Paste **bot token**
4. Set **allowed users/chats** (highly recommended)
5. Save + restart gateway if asked

If your build provides CLI binding commands, use those instead (check):

```bash
openclaw --help
openclaw telegram --help || true
```

## 8.3 Common Telegram error: Cerebras key not found

You may see something like:

```text
No API key found for provider "cerebras".
Auth store: ~/.openclaw/agents/main/agent/auth-profiles.json
```

### Why this happens

OpenClaw isolates credentials **per agent**. Telegram messages are executed under the Telegram-bound agent (often `main`). Even if the gateway sees your key globally, the agent may not.

### Fix: create the agent auth profile file

First, confirm agent directory exists:

```bash
ls -la ~/.openclaw/agents
```

If you see `main/`, proceed.

Create the expected directory + file:

```bash
mkdir -p ~/.openclaw/agents/main/agent
nano ~/.openclaw/agents/main/agent/auth-profiles.json
```

Paste:

```json
{
  "profiles": {
    "cerebras-default": {
      "provider": "cerebras",
      "api_key_env": "CEREBRAS_API_KEY"
    }
  },
  "defaults": {
    "cerebras": "cerebras-default"
  }
}
```

Lock it down:

```bash
chmod 700 ~/.openclaw/agents/main/agent
chmod 600 ~/.openclaw/agents/main/agent/auth-profiles.json
```

Restart gateway:

```bash
openclaw gateway restart
```

### Verify

Follow logs while messaging the bot:

```bash
openclaw logs --follow
```

Then send Telegram: `hello` or `/status`.

---

# 9. Run OpenClaw on system startup (systemd)

This is the most reliable way to keep your Telegram bot online.

## 9.1 Create a systemd **user service**

Create unit directory:

```bash
mkdir -p ~/.config/systemd/user
```

Create service file:

```bash
nano ~/.config/systemd/user/openclaw-gateway.service
```

Paste:

```ini
[Unit]
Description=OpenClaw Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/env openclaw gateway start
ExecStop=/usr/bin/env openclaw gateway stop
Restart=always
RestartSec=5
EnvironmentFile=%h/.openclaw/.env

[Install]
WantedBy=default.target
```

Reload + enable + start:

```bash
systemctl --user daemon-reload
systemctl --user enable openclaw-gateway
systemctl --user start openclaw-gateway
systemctl --user status openclaw-gateway --no-pager
```

## 9.2 Start at boot (without interactive login)

If you want OpenClaw to start at system boot even when you don’t log in:

```bash
sudo loginctl enable-linger $USER
```

Reboot test:

```bash
sudo reboot
```

After reboot:

```bash
systemctl --user status openclaw-gateway --no-pager
```

---

# 10. Security posture for agent systems

## 10.1 Secrets

* ✅ Put API keys in `~/.openclaw/.env`
* ✅ Reference keys by env name (`api_key_env`)
* ❌ Never commit keys to git

Permissions:

```bash
chmod 700 ~/.openclaw
chmod 600 ~/.openclaw/.env
chmod 600 ~/.openclaw/openclaw.json 2>/dev/null || true
chmod 600 ~/.openclaw/agents/main/agent/auth-profiles.json 2>/dev/null || true
```

## 10.2 Skills (least privilege)

Inside the GUI, enable only what you need:

* If Telegram bot is public-facing: **disable shell/exec** and any destructive file operations.
* Prefer allowlists (commands, domains, tools) where supported.

## 10.3 Telegram allowlist (strongly recommended)

Configure the integration so only your user/chat IDs can use the bot.

## 10.4 Firewall

Keep inbound closed unless explicitly needed.

---

# 11. Troubleshooting (exact errors → exact fixes)

## 11.1 `Failed to restart ssh.service: Unit ssh.service not found`

Cause: service name mismatch or SSH server missing.

Fix:

```bash
sudo apt install -y openssh-server
sudo systemctl enable ssh
sudo systemctl restart ssh
```

## 11.2 `i dont see either ssh or sshd`

Cause: OpenSSH server not installed.

Fix:

```bash
sudo apt install -y openssh-server
sudo systemctl start ssh
```

## 11.3 `ls: cannot access '~/.openclaw': No such file or directory`

Cause: onboarding not run or failed.

Fix:

```bash
openclaw onboard
ls -la ~/.openclaw
openclaw doctor
```

## 11.4 `Pass --to <E.164>, --session-id, or --agent`

Cause: CLI requires routing context.

Fix:

```bash
openclaw agents
openclaw agent --agent main --message "Hello"
```

## 11.5 `No API key found for provider "cerebras" (auth-profiles.json)`

Cause: per-agent auth store missing.

Fix:

```bash
mkdir -p ~/.openclaw/agents/main/agent
nano ~/.openclaw/agents/main/agent/auth-profiles.json
openclaw gateway restart
```

## 11.6 GUI won’t open

Check gateway:

```bash
openclaw gateway status
openclaw gateway start
```

Open manually:

```text
http://127.0.0.1:18789
```

## 11.7 Telegram bot not responding

Tail logs while sending message:

```bash
openclaw logs --follow
```

Also confirm gateway is running:

```bash
openclaw gateway status
```

---

## Final verification checklist

Run these and ensure no errors:

```bash
openclaw doctor
openclaw gateway status
openclaw models status
openclaw models status --plain
```

---

## Notes for publishing

Before pushing this README to GitHub:

* Confirm your repo contains **no** `~/.openclaw/.env`
* Confirm you didn’t paste any real tokens into screenshots
* Add `.env` to `.gitignore` if your repo includes example env files

---

**Provider:** Cerebras Inference API
**Example model:** `cerebras/gpt-oss-120b`
**Approach:** Security-first (least privilege + per-agent auth)
