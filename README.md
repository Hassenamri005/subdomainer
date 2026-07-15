# Subdomainer 🚀

**One-click nginx subdomain deployment for your VPS.**

A lightweight web UI that automates the routine of hosting multiple projects on
a single VPS: enter a subdomain (e.g. `crm.example.com`) and the app's internal
port, and it generates the nginx reverse-proxy config, tests it, reloads nginx,
and issues an SSL certificate — **without ever touching your other projects'
configs or ports.**

Built with FastAPI + vanilla JS. No database, no Docker required, no
dependencies beyond `fastapi` and `uvicorn`.

![mode](https://img.shields.io/badge/modes-local%20%7C%20prod-blue)
![python](https://img.shields.io/badge/python-3.10%2B-green)

---

## Features

- **Create a site in one click** — conflict check → generate config → enable →
  `nginx -t` → reload → certbot SSL, with each step reported OK/FAIL in the UI.
- **Conflict protection** — refuses to create a site if the domain or the port
  is already used by another nginx config, and tells you which file owns it.
- **Live port check** — as you type a port, see instantly whether it's free in
  nginx, whether an app is actually listening on it, and which process.
- **Config editor** — view and edit any site's nginx config in the browser.
  Saving backs up the current version, runs `nginx -t`, and applies; if the
  test fails, the previous working version is restored automatically.
- **SSL on demand** — sites without a certificate show a `+ ssl` button that
  runs `certbot --nginx` with automatic HTTP→HTTPS redirect. Config is backed
  up first and restored if certbot fails.
- **Automatic rollback everywhere** — a bad config can never take nginx down.
- **Safe disable** — disabling a site renames its config to a timestamped
  backup instead of deleting it.
- **Local mode** — the entire flow runs against a `./sandbox` folder on your
  laptop: no sudo, no certbot, no risk.

## Screenshot workflow

```
┌──────────────────────┐   ┌─────────────────────────────┐
│ New subdomain        │   │ Result — success            │
│ crm.example.com      │   │ OK  Conflict check          │
│ Port: 3001           │   │ OK  Write config            │
│ ✓ port 3001 is free  │   │ OK  Enable site             │
│ [x] SSL  [ ] WebSocket│  │ OK  Test nginx config       │
│ (Preview) (Create)   │   │ OK  Reload nginx            │
└──────────────────────┘   │ OK  Issue SSL certificate   │
                           └─────────────────────────────┘
```

---

## Quick start (local, safe)

```bash
git clone https://github.com/<you>/subdomainer.git
cd subdomainer
python3 -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install fastapi uvicorn

MODE=local uvicorn app:app --reload --port 9000
# Windows PowerShell:  $env:MODE="local"; uvicorn app:app --reload --port 9000
```

Open **http://localhost:9000** and try:

1. Create `crm.example.com` on port `3001` → all steps green.
2. Create `erp.example.com` on the **same** port → blocked: *port already proxied*.
3. Type a port in the field → live status appears under it.
4. Click **edit** on a site, change something, **Save & apply**.
5. Click **+ ssl** on a site without a lock → simulated certbot flow.

Everything is written to `./sandbox/sites-available` and
`./sandbox/sites-enabled` — inspect them freely, delete the folder to reset.

### Optional: test against a real local nginx

```bash
sudo apt install nginx
sudo MODE=prod venv/bin/uvicorn app:app --port 9000
```

Add fake domains to `/etc/hosts` (`127.0.0.1  crm.example.local`), create the
site with **SSL unchecked** (certbot can't issue certs for `.local`), run any
app on the target port (`python3 -m http.server 3001`), and visit
http://crm.example.local. For local HTTPS use
[mkcert](https://github.com/FiloSottile/mkcert).

---

## VPS deployment

### 1. Requirements on the VPS
```bash
sudo apt install nginx certbot python3-certbot-nginx python3-venv
```

### 2. Install the app
```bash
sudo git clone https://github.com/<you>/subdomainer.git /opt/subdomainer
cd /opt/subdomainer
python3 -m venv venv && source venv/bin/activate
pip install fastapi uvicorn
```

### 3. DNS (one-time)
Add a wildcard A record so new subdomains need zero DNS work:
```
*.example.com  →  YOUR_VPS_IP
```

### 4. Limited sudo (the app never gets full root)
```bash
sudo visudo -f /etc/sudoers.d/subdomainer
```
```
youruser ALL=(root) NOPASSWD: /usr/sbin/nginx -t, /usr/bin/systemctl reload nginx, /usr/bin/certbot *
```

### 5. Systemd service
```bash
sudo tee /etc/systemd/system/subdomainer.service <<'EOF'
[Unit]
Description=Subdomainer - nginx subdomain manager
After=network.target

[Service]
User=youruser
WorkingDirectory=/opt/subdomainer
Environment=MODE=prod
Environment=CERT_EMAIL=admin@example.com
ExecStart=/opt/subdomainer/venv/bin/uvicorn app:app --host 127.0.0.1 --port 9000
Restart=always

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl enable --now subdomainer
```

### 6. Access it — securely
The service binds to `127.0.0.1` only. **Never expose it publicly without
authentication** — it can modify your web server. Use an SSH tunnel:

```bash
ssh -L 9000:localhost:9000 user@your-vps
# then open http://localhost:9000 locally
```

### 7. Day-to-day workflow
1. Deploy your app on a free port: `pm2 start app.js -- --port 3005`
2. Open the UI → `newapp.example.com` + `3005` → **Create site**
3. Live with SSL in under a minute. Other projects untouched.

Certificate **renewal** is handled by certbot's own systemd timer
(`systemctl list-timers | grep certbot` to verify) — nothing to do here.

---

## Configuration

| Env var | Default | Purpose |
|---|---|---|
| `MODE` | `local` | `local` = sandbox simulation, `prod` = real /etc/nginx + certbot |
| `CERT_EMAIL` | — | Email passed to certbot for Let's Encrypt registration (set your own) |

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/sites` | List all sites with domain, port, SSL and enabled status |
| GET | `/api/port/{port}` | Port status: proxied by which config, listening process |
| POST | `/api/check` | Dry-run: conflict check + config preview, writes nothing |
| POST | `/api/create` | Full pipeline: write → enable → test → reload → SSL |
| GET | `/api/config/{domain}` | Read a site's raw nginx config |
| POST | `/api/config/{domain}` | Save edited config (backup → test → apply, auto-restore on failure) |
| POST | `/api/ssl/{domain}` | Issue SSL cert for an existing site via certbot |
| POST | `/api/delete/{domain}` | Disable a site (config renamed to timestamped backup) |

## Safety model

- **Isolation** — only ever creates/edits one file per subdomain; never opens
  other configs for writing.
- **Refuse over guess** — duplicate domain or port is a hard stop before any
  write happens.
- **Test before apply** — every change goes through `nginx -t`; failures
  trigger automatic restore of the previous working version.
- **Backups, not deletes** — edits and disables produce timestamped `.bak-` /
  `.deleted-` files next to the config.
- **Path traversal blocked** — domain names are validated and resolved paths
  are checked against the sites directory.
- **IPv4-safe configs** — generated configs skip `listen [::]:80;` so they work
  on machines without IPv6. If your VPS has IPv6 **and** an AAAA record, add
  the line back via the config editor.

## Project structure

```
subdomainer/
├── app.py                # FastAPI backend (all logic, ~450 lines)
├── templates/
│   └── index.html        # single-page UI (vanilla JS, no build step)
└── README.md
```

## License

MIT