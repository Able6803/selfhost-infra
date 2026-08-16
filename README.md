# selfhost-infra

Manifest and hardening runbook for a self-hosted media/document stack on an
Oracle Cloud **Always Free ARM** instance. Everything inbound is closed except
key-only SSH; all services are exposed through a single Cloudflare tunnel.

## Architecture

```
Internet
   │  HTTPS
   ▼
Cloudflare Tunnel (cloudflared, systemd)
   │  127.0.0.1 only
   ├── read.example.tld  → Kavita (ebooks)          :5083
   ├── tv.example.tld    → Jellyfin (media)         :8096
   └── shelf.example.tld → Shelfmark (book ingest)  :8084
   └── catch-all → 404
```

- **Host:** Oracle ARM Always Free (4 OCPU / 24 GB / 200 GB boot volume)
- **Runtime:** Docker (containers bind 127.0.0.1 only — no direct exposure)
- **Ingress:** single Cloudflare tunnel; every unknown hostname 404s
- **OS:** Ubuntu, unattended upgrades + daily auto-reboot (06:00 UTC)

## Hardening (applied)

| Layer | Policy |
|---|---|
| SSH | Key-only (`PasswordAuthentication no`), `MaxAuthTries 3`, `LoginGraceTime 30` |
| fail2ban | Enabled and running |
| Firewall | Default-deny inbound; only 22/tcp open; 111/tcp and 631/tcp explicitly dropped |
| Updates | Daily `apt update && upgrade && autoremove` via root crontab at 06:00 UTC |
| Secrets | All credential files `chmod 600` |
| Tunnel | Credentials file outside the repo (see `.gitignore`) |

## Files

- `docker-compose.yml` — the full stack (Shelfmark, Kavita, Jellyfin)
- `cloudflared/config.example.yml` — tunnel template (IDs redacted)
- `hardening/runbook.md` — step-by-step rebuild + restore procedure

## Rebuild from scratch (summary)

1. `apt install docker.io cloudflared fail2ban` → apply hardening steps above
2. `docker compose up -d`
3. Drop real tunnel credentials into `~/.cloudflared/` (from password manager)
4. Copy `cloudflared/config.example.yml` → `/etc/cloudflared/config.yml`, set real hostnames
5. `systemctl enable --now cloudflared`

Full procedure: `hardening/runbook.md`.
