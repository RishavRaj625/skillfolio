# Skillfolio (SSPS) — Cloud Deployment & Operations Guide

This guide covers single-instance Linux cloud deployment (Render with persistent disk or an equivalent Linux VPS behind an HTTPS reverse proxy).

---

## 1. Hosting Requirements & Storage Notes

* **Runtime**: Python 3.10+ (tested on 3.11 / 3.12), Waitress WSGI (`requirements.txt`).
* **Database**: Embedded SQLite (`ssps.db` in WAL mode) stored in `SSPS_DATA_DIR` (defaults to `./instance`).
* **Free Tier vs Persistent Storage**: [`render.yaml`](render.yaml) defaults to Render's **Free** plan so you can deploy and generate a live `https://<app>.onrender.com` URL immediately with zero billing setup. Note that Free tier storage is ephemeral (SQLite data resets when the service spins down or redeploys). For permanent database persistence across deploys, switch `plan: starter` and attach a **Persistent Disk** mounted at `/var/data` with `SSPS_DATA_DIR=/var/data`.
* **Single-Instance Constraint**: SQLite in WAL mode supports concurrent threads inside one Waitress process (`threads=8`), not multi-node horizontal scaling across separate containers.

---

## 2. Environment Variables (All Optional)

No environment variables are required to start locally or deploy on Render. When running on Render (`RENDER=true`), `app.py` automatically enables `ProxyFix`, HTTPS cookies/HSTS, `0.0.0.0:$PORT` Waitress binding, and an auto-generated `secret.key`.

| Variable | Default | Notes |
| :--- | :--- | :--- |
| `PORT` | `5000` | Assigned automatically by Render. Causes `app.py` to bind `0.0.0.0:$PORT` via Waitress. |
| `SSPS_SECRET_KEY` | Auto-generated `secret.key` (`0600`) | Optional override for Flask session signing. Render Blueprint auto-generates it. |
| `SSPS_ADMIN_PASSWORD` | Browser setup at `/admin` | Optional 12+ character password to pre-seed `admin` on startup. If omitted, create the initial admin in your browser on first visit. |
| `SSPS_HTTPS` | `1` on Render, `0` locally | Enables `SESSION_COOKIE_SECURE=True` and `Strict-Transport-Security`. |
| `SSPS_TRUST_PROXY` | `1` on Render, `0` locally | Enables Werkzeug `ProxyFix` so rate limiting and scheme detection read trusted proxy headers. |
| `SSPS_DATA_DIR` | `./instance` | Private directory storing `ssps.db` and `secret.key` (set to `/var/data` when using a Persistent Disk). |

---

## 3. Deploying on Render

### Option A: Blueprint (`render.yaml`)
1. Push the repository to GitHub (excluding `instance/`, `.env`, `.venv/`, `__pycache__/`, `*.db`).
2. In Render Dashboard, select **New → Blueprint**, connect your repository, and click **Apply**.
3. Open your generated `https://<service>.onrender.com` link and create your administrator account on `/admin`.

### Option B: Manual Web Service
1. In Render Dashboard, select **New → Web Service** and connect your repository.
2. Set **Build Command**: `pip install -r requirements.txt`
3. Set **Start Command**: `python app.py`
4. Set **Health Check Path**: `/healthz`
5. Click **Create Web Service** (no environment variables required). Open the generated URL to set up the initial admin account.

---

## 4. Deploying on a Linux VPS (Nginx + Systemd)

1. Provision a Python venv outside the web root and install server dependencies only:
   ```bash
   python3 -m venv /opt/ssps/venv
   /opt/ssps/venv/bin/pip install -r requirements.txt
   ```
2. Create a private data directory owned by the service user:
   ```bash
   sudo mkdir -p /var/lib/ssps
   sudo chown ssps:ssps /var/lib/ssps
   sudo chmod 700 /var/lib/ssps
   ```
3. Configure environment variables (`PORT=8000`, `SSPS_DATA_DIR=/var/lib/ssps`, `SSPS_HTTPS=1`, `SSPS_TRUST_PROXY=1`, `SSPS_SECRET_KEY=...`, `SSPS_ADMIN_PASSWORD=...`) and run `python app.py` under `systemd`.
4. Terminate TLS in **Nginx** or **Caddy**, configure reverse-proxy login rate limiting (`limit_req` on `/api/login` and `/api/register`), and forward `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` to `127.0.0.1:8000`.

---

## 5. Database Backup, Migration & Restoration

Always use [`db_maintenance.py`](db_maintenance.py) (`sqlite3.Connection.backup()`) rather than copying `ssps.db` blindly while WAL mode is active:

```bash
# Consistent online backup (safe while server is running)
SSPS_DATA_DIR=/var/data python db_maintenance.py backup /var/backups/ssps_$(date +%F).db

# Stop app before restoring into production SSPS_DATA_DIR
SSPS_DATA_DIR=/var/data python db_maintenance.py restore /var/backups/ssps_2026-12-02.db
```

Schema migrations run automatically and idempotently in `app.init()` on startup (adding `is_public`, `show_email`, and replacing legacy plaintext `auth_tokens` with hashed `token_hash` rows without altering portfolio records).

---

## 6. Rollback Procedure

1. Put the service in maintenance mode or stop incoming traffic.
2. Restore the previous release commit/deploy in Render (**Deploys → Rollback to previous deploy**) or `git checkout <previous-tag>`.
3. If a database backup was taken prior to deploy, restore via `python db_maintenance.py restore <backup.db>`.
4. Verify `GET /healthz` returns `200 {"ok": true}` before reopening traffic.

---

## 7. Pre-Deployment Verification Summary

* **Dependency Audit (`pip-audit -r requirements.txt`):** `No known vulnerabilities found` (verified via isolated temporary environment).
* **Production Startup Check (`PORT=15101`, `SSPS_HTTPS=1`, `SSPS_TRUST_PROXY=1`):** Verified `0.0.0.0:15101` Waitress binding, `Strict-Transport-Security`, `Secure; HttpOnly; SameSite=Lax` cookies, and `/healthz` (`200 {"ok": true}`).
* **Browser E2E & Persistence (`Playwright Chromium`):** Verified Portal Hub, Admin Console, Student Portal, Faculty Portal, Public Portfolio privacy, dark mode, `375x812` mobile responsiveness, restart persistence, and `db_maintenance.py backup`/`restore`.
