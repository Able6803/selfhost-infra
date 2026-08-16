# Hardening & Rebuild Runbook

Verified state of the production host. Reapply in order on any fresh box.

## 1. OS updates

```bash
sudo apt update && sudo apt upgrade -y
# root crontab (crontab -e as root):
0 6 * * * /usr/bin/apt-get update && /usr/bin/apt-get upgrade -y && /usr/bin/apt-get autoremove -y >> /var/log/apt-auto-update.log 2>&1
```

## 2. SSH

`/etc/ssh/sshd_config`:

```
PasswordAuthentication no
MaxAuthTries 3
LoginGraceTime 30
```

```bash
sudo systemctl restart ssh
```

## 3. fail2ban

```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```

## 4. Firewall — default deny

Open only 22/tcp inbound. Explicitly drop noise ports:

```bash
# iptables equivalent of the applied policy:
#   ACCEPT established/related
#   ACCEPT tcp/22
#   DROP   tcp/111 (rpcbind)
#   DROP   tcp/631 (cups)
#   DROP   everything else inbound
```

Verify: `ss -tlnp` should show only `0.0.0.0:22` bound to external interfaces.

## 5. Docker stack

```bash
docker compose up -d          # from repo root
# all containers bind 127.0.0.1 — check with: docker ps
```

## 6. Cloudflare tunnel

1. Restore `<TUNNEL_ID>.json` + `cert.pem` from password manager into `~/.cloudflared/`
2. `chmod 600 ~/.cloudflared/*`
3. Copy `cloudflared/config.example.yml` → `/etc/cloudflared/config.yml`
4. Replace hostnames and tunnel ID
5. `sudo systemctl enable --now cloudflared`

## 7. Verification checklist

- [ ] `ss -tlnp` — only 22/tcp externally
- [ ] `systemctl is-active fail2ban docker cloudflared` — all active
- [ ] `docker ps` — shelfmark, kavita, jellyfin healthy
- [ ] Each tunnel hostname serves; unknown hostnames 404
- [ ] `chmod 600` on all credential files
