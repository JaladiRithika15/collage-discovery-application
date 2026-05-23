# Deployment Guide

Follow these steps to get live URLs for the CollegeDiscovery MVP.

## Option A: Railway (Backend + DB) + Vercel (Frontend)

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "CollegeDiscovery MVP"
git remote add origin https://github.com/YOUR_USERNAME/college-discovery.git
git push -u origin main
```

### Step 2 — Deploy Backend on Railway

1. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub
2. Select your repo, set **Root Directory** to `backend`
3. Add **PostgreSQL** service → Railway auto-injects `DATABASE_URL`
4. Add variables:
   | Variable | Value |
   |----------|-------|
   | `CORS_ORIGIN` | `https://YOUR-VERCEL-APP.vercel.app` |
   | `PORT` | `4000` |
5. Deploy. Railway runs migrations + seed via `railway.json`
6. Copy your public API URL (e.g. `https://college-discovery-api-production.up.railway.app`)

Test: `curl https://YOUR-API.up.railway.app/health`

### Step 3 — Deploy Frontend on Vercel

1. Go to [vercel.com](https://vercel.com) → Add New Project → Import GitHub repo
2. Set **Root Directory** to `frontend`
3. Add environment variable:
   | Variable | Value |
   |----------|-------|
   | `NEXT_PUBLIC_API_URL` | Your Railway API URL |
4. Deploy
5. Copy your Vercel URL (e.g. `https://college-discovery.vercel.app`)

### Step 4 — Update CORS

Go back to Railway → update `CORS_ORIGIN` to your exact Vercel URL → redeploy.

---

## Option B: Render (Backend + DB) + Vercel (Frontend)

1. Connect repo on [render.com](https://render.com)
2. Use `backend/render.yaml` blueprint (creates API + free Postgres)
3. Set `CORS_ORIGIN` manually in Render dashboard
4. Deploy frontend on Vercel with `NEXT_PUBLIC_API_URL` pointing to Render API URL

---

## Free PostgreSQL (No Docker locally)

If Docker is not installed, use [Neon](https://neon.tech):

1. Create a free project → copy connection string
2. Set in `backend/.env`:
   ```
   DATABASE_URL="postgresql://..."
   ```
3. Run:
   ```bash
   cd backend
   npx prisma db push
   npm run db:seed
   npm run dev
   ```

---

## Post-Deploy Checklist

- [ ] `GET /health` returns `{ status: "ok" }`
- [ ] `GET /api/colleges` returns 25 colleges
- [ ] Frontend home page loads college cards
- [ ] Compare page works with 2+ colleges
- [ ] Predictor returns results for JEE rank 5000

Update live URLs in `README.md` after deployment.
