# Deploying EY Contact Navigator on Railway

## Prerequisites
- A [Railway](https://railway.app) account
- Git installed locally

## Quick Deploy

### 1. Initialize git repo
```bash
cd navigator_v10
git init
git add .
git commit -m "Initial commit — Contact Navigator v10"
```

### 2. Deploy via Railway CLI (option A)
```bash
npm install -g @railway/cli
railway login
railway init          # creates a new project
railway up            # deploys
```

### 3. Deploy via GitHub (option B — recommended)
1. Push to a GitHub repo
2. In Railway dashboard → **New Project** → **Deploy from GitHub repo**
3. Select the repo — Railway auto-detects the Procfile and builds

### 4. Set environment variables
In Railway dashboard → your service → **Variables**:

| Variable     | Value                          |
|-------------|--------------------------------|
| `SECRET_KEY` | A strong random string (required) |

> `PORT` is automatically injected by Railway — do not set it manually.

Generate a secret key:
```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

### 5. Verify
Once deployed, Railway gives you a public URL like `https://your-app.up.railway.app`.
Default login: **admin / admin123** (change immediately after first login).

---

## Important Caveats

### Ephemeral filesystem
Railway containers have an **ephemeral filesystem**. On every redeploy:
- The SQLite database is recreated (user accounts reset to defaults)
- Any uploaded client files are lost
- In-memory state resets

**This is fine for demos and client presentations**, but if you need persistent data, you'd need to add a Railway-managed PostgreSQL/MySQL service and migrate from SQLite.

### Workers & state
The app runs 2 gunicorn workers. Each worker maintains its own in-memory `STATE` dict. For a single-user demo this is a non-issue. For concurrent multi-user access, consider reducing to `--workers 1` in the Procfile if you see inconsistencies.

### Deployment size
The `data/raw/` Excel files (~10 MB) are bundled with the deploy. Railway's free tier allows up to 500 MB, so this is well within limits.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Build fails on Python version | Ensure `runtime.txt` exists with `python-3.11.11` |
| App crashes on startup | Check Railway logs — likely a missing env var or import error |
| Health check fails | The `healthcheckPath = "/"` redirects to `/login` — this returns 200, so it should pass |
| Large file upload fails | `MAX_CONTENT_LENGTH` is set to 50 MB — Railway's request size limit may be lower on free tier |
