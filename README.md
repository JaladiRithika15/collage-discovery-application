# CollegeDiscovery — College Discovery & Decision Platform

A production-grade MVP inspired by [Careers360](https://www.careers360.com/) and [Collegedunia](https://collegedunia.com/). Helps students discover colleges, compare options, and predict admission chances.

## Features Built (4/6)

| # | Feature | Status |
|---|---------|--------|
| 1 | **College Listing + Search** — cards, search, filters (location, fees, course), load-more pagination | ✅ |
| 2 | **College Detail Page** — overview, courses, placements, reviews | ✅ |
| 3 | **Compare Colleges** — select 2–3, side-by-side comparison table | ✅ |
| 4 | **Admission Predictor** — JEE / NEET / CUET rank → matching colleges | ✅ |

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 16, React, Tailwind CSS |
| Backend | Node.js, Express 5, TypeScript |
| Database | PostgreSQL + Prisma ORM |
| Deployment | Vercel (frontend) + Railway (backend + DB) |

## Project Structure

```
college-discovery/
├── frontend/          # Next.js app
├── backend/           # Express REST API
├── docker-compose.yml # Local PostgreSQL
└── README.md
```

## Quick Start (Local)

### Prerequisites

- Node.js 20+
- Docker (for PostgreSQL) OR a hosted Postgres URL

### 1. Start Database

```bash
docker compose up -d
```

### 2. Backend

```bash
cd backend
npm install
npx prisma db push
npm run db:seed
npm run dev
```

API runs at **http://localhost:4000**

### 3. Frontend

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

App runs at **http://localhost:3000**

Set in `frontend/.env.local`:

```
NEXT_PUBLIC_API_URL=http://localhost:4000
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| GET | `/api/colleges` | List colleges (search, filters, pagination) |
| GET | `/api/colleges/filters/meta` | Filter options (states, courses) |
| GET | `/api/colleges/:slug` | College detail |
| GET | `/api/colleges/compare?ids=1,2,3` | Compare 2–3 colleges |
| POST | `/api/predictor` | Predict colleges by exam + rank |
| GET | `/api/predictor/exams` | List supported exams |

### Example Requests

```bash
# Search IIT colleges in Maharashtra under 5L fees
curl "http://localhost:4000/api/colleges?search=IIT&location=Maharashtra&feesMax=500000"

# Predict JEE rank 5000
curl -X POST http://localhost:4000/api/predictor \
  -H "Content-Type: application/json" \
  -d '{"exam":"JEE","rank":5000}'
```

## Deployment

### Backend + Database → Railway

1. Create a [Railway](https://railway.app) project
2. Add **PostgreSQL** plugin → copy `DATABASE_URL`
3. Deploy `backend/` folder (GitHub connect or `railway up`)
4. Set environment variables:
   - `DATABASE_URL` — from Railway Postgres
   - `PORT` — `4000`
   - `CORS_ORIGIN` — your Vercel frontend URL (e.g. `https://your-app.vercel.app`)
5. Railway runs `prisma db push`, seeds data, and starts the API (see `railway.json`)

### Frontend → Vercel

1. Import `frontend/` to [Vercel](https://vercel.com)
2. Set environment variable:
   - `NEXT_PUBLIC_API_URL` — your Railway API URL (e.g. `https://your-api.up.railway.app`)
3. Deploy

### Live URLs (fill after deploy)

| Service | URL |
|---------|-----|
| Frontend | `https://YOUR-APP.vercel.app` |
| Backend API | `https://YOUR-API.up.railway.app` |

## Data

- **25 colleges** seeded (IITs, NITs, private universities, medical, law, MBA)
- Each college has courses, placements, reviews, and predictor cut-off rules
- All data stored in PostgreSQL — no hardcoded UI lists

## Screenshots / Pages

- `/` — College listing with search & filters
- `/colleges/[slug]` — Detail page (courses, placements, reviews)
- `/compare` — Side-by-side comparison
- `/predictor` — Rank-based college predictor

## License

MIT — Built as an MVP for educational purposes.
