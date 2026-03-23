# CLAUDE.md — BrandRep.io Development Guide

This file is the single source of truth for building the BrandRep.io platform.
Read this entire file before writing any code. Follow it module by module, in order.
Do not skip ahead. Do not begin a new module until the current one is fully tested and working.

---

## Project Overview

BrandRep.io is an internal web application for BrandRep's team to automate LinkedIn influencer discovery.

The platform:
1. Lets the internal team create brand profiles
2. Automatically discovers LinkedIn influencers based on brand context
3. Enriches those profiles with public data
4. Filters them based on brand criteria
5. Lets the team (and optionally clients via a share link) review and approve/reject influencers

**It is NOT a public marketing website. It is a web app.**

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), hosted on Vercel |
| Backend | Python 3.11, FastAPI, hosted on Railway |
| Database | PostgreSQL via Supabase |
| Auth | Supabase Auth (email+password and magic link) |
| Crawler | Playwright (headless Chromium) |
| Search | Google Custom Search API |
| LLM | OpenAI GPT-4o-mini (or Anthropic Claude Haiku) |
| Container | Docker |
| Registry | GitHub Container Registry (ghcr.io) |
| CI/CD | GitHub Actions (manual deploy is fine for Week 1) |

---

## URLs

| Service | URL |
|---|---|
| Frontend | app.brandrep.io (Vercel) |
| Backend API | backend.brandrep.io (Railway) |
| Database | Supabase project URL (internal) |

---

## Repository Structure

```
brandrep/
├── frontend/                  # Next.js app
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── (app)/
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx
│   │   │   ├── brands/
│   │   │   │   ├── [id]/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── review/
│   │   │   └── [token]/
│   │   │       └── page.tsx
│   │   └── layout.tsx
│   ├── components/
│   ├── lib/
│   │   ├── supabase.ts        # Supabase client
│   │   └── api.ts             # Backend API client
│   ├── .env.local
│   └── package.json
│
├── backend/                   # FastAPI app
│   ├── main.py                # FastAPI app + all routes
│   ├── job_runner.py          # Background job polling loop (separate process)
│   ├── db.py                  # Supabase/PostgreSQL connection helpers
│   ├── auth.py                # JWT verification middleware
│   ├── modules/
│   │   ├── brands.py          # Brand CRUD logic
│   │   ├── jobs.py            # Job creation and status logic
│   │   ├── discovery.py       # Phase 1: LLM query gen + Google search
│   │   ├── enrichment.py      # Phase 2: Playwright LinkedIn crawler
│   │   ├── filtering.py       # Phase 3: Sequential filters
│   │   └── share.py           # Share link generation + public endpoints
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env
│
└── CLAUDE.md                  # This file
```

---

## Critical Architecture Rules

Read these before touching any code. These are non-negotiable.

1. **Frontend talks to Supabase ONLY for authentication.** All other data (brands, influencers, jobs) goes through the Python backend API. Do NOT use Supabase's JS client to query application data directly.

2. **The backend has TWO processes.** `main.py` runs the FastAPI web server. `job_runner.py` runs the background polling loop. Both start inside the same Docker container. They communicate ONLY through the database — never directly.

3. **Jobs are never run inline.** When the frontend triggers a discovery job, FastAPI creates a DB row and responds immediately. The JobRunner picks it up separately. FastAPI never awaits the job result.

4. **HTTP polling only.** The frontend polls `GET /api/jobs/{id}` every 2 seconds for status updates. No WebSockets, no SSE.

5. **All routes except share endpoints require authentication.** The share endpoints (`/api/share/{token}/...`) are intentionally public — secured only by an unguessable UUID token.

6. **Never use serverless for the backend.** Railway must be configured as an always-on service, not serverless. The JobRunner loop must stay alive between requests.

---

## Environment Variables

### Backend (`backend/.env`)

```env
# Supabase
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_SERVICE_KEY=eyJhbGci...        # service_role key — full DB access, never expose

# Google Custom Search
GOOGLE_API_KEY=AIzaSy...
GOOGLE_SEARCH_ENGINE_ID=abc123...

# LLM
OPENAI_API_KEY=sk-...
LLM_MODEL=gpt-4o-mini

# App
ENVIRONMENT=development
ALLOWED_ORIGINS=http://localhost:3000,https://app.brandrep.io
JOB_POLL_INTERVAL_SECONDS=5
```

### Frontend (`frontend/.env.local`)

```env
# Supabase — public keys, safe to expose
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...

# Backend API
NEXT_PUBLIC_API_URL=http://localhost:8000   # change to https://backend.brandrep.io in production
```

---

## Database Schema

Run these SQL statements in the Supabase SQL editor to create all tables.

```sql
-- Enable UUID generation
create extension if not exists "pgcrypto";

-- BRANDS table
create table brands (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  domain text not null,
  context jsonb not null default '{}',
  filter_config jsonb not null default '{}',
  created_by uuid references auth.users(id) on delete set null,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- JOBS table
create table jobs (
  id uuid primary key default gen_random_uuid(),
  brand_id uuid not null references brands(id) on delete cascade,
  platform text not null default 'linkedin',
  status text not null default 'pending',   -- pending | running | completed | failed
  current_phase int,                         -- 1, 2, or 3
  phase1_count int default 0,
  phase2_count int default 0,
  phase3_count int default 0,
  error_message text,
  created_at timestamptz not null default now(),
  started_at timestamptz,
  completed_at timestamptz
);

-- INFLUENCERS table
-- ⚠️ SCHEMA NOTE: This table will evolve once the client PDF is reviewed.
-- The raw_data JSONB column stores ALL extracted profile data as a flexible blob.
-- The named columns (name, headline, etc.) are indexed shortcuts for fast filtering only.
-- When new fields are confirmed, add them with: ALTER TABLE influencers ADD COLUMN x type;
-- Never wait for the final schema — always write everything to raw_data first.
create table influencers (
  id uuid primary key default gen_random_uuid(),
  brand_id uuid not null references brands(id) on delete cascade,
  job_id uuid not null references jobs(id) on delete cascade,
  platform text not null default 'linkedin',
  profile_url text not null,
  raw_data jsonb default '{}',        -- ALL extracted data lives here, always populated first
  name text,                          -- shortcut for display
  follower_count int,                 -- shortcut for Filter 1 (follower count)
  location text,                      -- shortcut for Filter 2 (location)
  email text,                         -- only if publicly visible on the profile
  headline text,                      -- shortcut for Filter 3 (keyword matching)
  phase3_passed boolean default false,
  review_status text not null default 'unreviewed',  -- unreviewed | approved | rejected
  reviewed_by text,                                   -- internal | client
  created_at timestamptz not null default now(),
  unique(brand_id, profile_url)
);

-- SHARE LINKS table
create table share_links (
  id uuid primary key default gen_random_uuid(),
  brand_id uuid not null references brands(id) on delete cascade,
  token text not null unique default encode(gen_random_bytes(32), 'hex'),
  created_by uuid references auth.users(id) on delete set null,
  created_at timestamptz not null default now(),
  is_active boolean not null default true
);

-- Indexes for performance
create index on jobs(brand_id);
create index on jobs(status);
create index on influencers(brand_id);
create index on influencers(job_id);
create index on influencers(review_status);
create index on influencers(phase3_passed);
create index on share_links(token);
```

### filter_config JSONB shape

```json
{
  "follower_min": 1000,
  "follower_max": 50000,
  "locations_include": ["United States", "Canada"],
  "locations_exclude": [],
  "keywords_required": ["marketing", "growth"],
  "keywords_excluded": [],
  "llm_instructions": "Exclude profiles that appear to be based in India. Prefer B2B SaaS content creators."
}
```

### context JSONB shape (placeholder — update after client PDF is received)

```json
{
  "brand_name": "Acme Corp",
  "industry": "B2B SaaS",
  "target_audience": "Marketing managers at mid-size companies",
  "content_topics": "Growth marketing, demand generation, marketing ops",
  "brand_description": "We help marketing teams automate their reporting...",
  "competitors": "HubSpot, Marketo",
  "tone": "Professional but approachable"
}
```

---

## API Reference

All authenticated endpoints require the header:
`Authorization: Bearer <supabase_jwt>`

### Auth

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/auth/me` | ✅ Required | Validates token, returns current user |

### Brands

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/brands` | ✅ Required | List all brands |
| POST | `/api/brands` | ✅ Required | Create a brand |
| GET | `/api/brands/{brand_id}` | ✅ Required | Get single brand |
| PATCH | `/api/brands/{brand_id}` | ✅ Required | Update brand |

### Jobs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/brands/{brand_id}/discover` | ✅ Required | Enqueue discovery job |
| GET | `/api/jobs/{job_id}` | ✅ Required | Get job status + progress |

### Influencers

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/brands/{brand_id}/influencers` | ✅ Required | Get influencer lists (by review_status) |
| PATCH | `/api/influencers/{influencer_id}/review` | ✅ Required | Accept/reject (internal team) |

### Share

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/brands/{brand_id}/share` | ✅ Required | Generate share link |
| GET | `/api/share/{token}/influencers` | 🌐 Public | Get influencers for share view |
| PATCH | `/api/share/{token}/influencers/{influencer_id}/review` | 🌐 Public | Accept/reject (client) |

---

---

# MODULE BUILD GUIDE

Build modules in this exact order. Do not start the next module until the current one is tested end-to-end.

---

## MOD-00 — Infrastructure Setup

**Goal:** Docker container running locally and deployed to Railway. Supabase project created. All env vars set.

**Estimated time:** 1 day

### Step 1 — Supabase

1. Go to supabase.com, create a new project
2. In the SQL editor, run the full schema SQL from the Database Schema section above
3. Go to Project Settings → API and copy:
   - Project URL → `SUPABASE_URL`
   - `anon` public key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `service_role` secret key → `SUPABASE_SERVICE_KEY`

### Step 2 — Backend Dockerfile

Create `backend/Dockerfile`:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies for Playwright
RUN apt-get update && apt-get install -y \
    wget \
    gnupg \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Install Playwright and Chromium
RUN playwright install chromium --with-deps

# Copy app code
COPY . .

EXPOSE 8000

# Start both FastAPI server and JobRunner
CMD ["bash", "-c", "python job_runner.py & uvicorn main:app --host 0.0.0.0 --port 8000"]
```

Create `backend/requirements.txt`:

```
fastapi==0.111.0
uvicorn==0.29.0
supabase==2.4.3
python-dotenv==1.0.1
httpx==0.27.0
playwright==1.44.0
openai==1.30.0
python-jose==3.3.0
pydantic==2.7.0
```

### Step 3 — Minimal FastAPI app to test Docker

Create `backend/main.py`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
import os
from dotenv import load_dotenv

load_dotenv()

app = FastAPI(title="BrandRep API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=os.getenv("ALLOWED_ORIGINS", "http://localhost:3000").split(","),
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/health")
def health():
    return {"status": "ok"}
```

Create `backend/job_runner.py`:

```python
import time
import os
from dotenv import load_dotenv

load_dotenv()

def main():
    print("JobRunner started. Polling every 5 seconds...")
    while True:
        # Placeholder — real logic added in MOD-03
        print("JobRunner tick")
        time.sleep(int(os.getenv("JOB_POLL_INTERVAL_SECONDS", 5)))

if __name__ == "__main__":
    main()
```

### Step 4 — Build and test Docker locally

```bash
cd backend
docker build -t brandrep-backend .
docker run -p 8000:8000 --env-file .env brandrep-backend
# Visit http://localhost:8000/health — should return {"status": "ok"}
```

### Step 5 — GitHub setup

```bash
git init
git remote add origin https://github.com/YOUR_USERNAME/brandrep.git
git add .
git commit -m "initial scaffold"
git push -u origin main
```

### Step 6 — Railway deploy

1. Go to railway.app → New Project → Deploy from GitHub repo
2. Select your repo, select the `backend/` directory
3. Set all backend env vars in Railway's Variables tab
4. Make sure the service is set to **always-on** (not serverless)
5. Railway gives you a public URL like `brandrep-backend.up.railway.app`
6. Send that URL to mentor for DNS mapping to `backend.brandrep.io`

### Step 7 — Next.js scaffold

```bash
cd frontend
npx create-next-app@latest . --typescript --tailwind --app --no-src-dir
npm install @supabase/supabase-js @supabase/ssr
```

### ✅ MOD-00 Complete When:
- `GET /health` returns 200 on Railway URL
- Docker builds locally without errors
- Supabase tables exist (verify in Table Editor)
- Frontend runs locally with `npm run dev`

---

## MOD-01 — Authentication

**Goal:** Users can sign in and sign up. Backend validates JWT tokens. All app routes are protected.

**Estimated time:** 2 days

### Supabase client setup

Create `frontend/lib/supabase.ts`:

```typescript
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

### Login page

Create `frontend/app/(auth)/login/page.tsx`:
- Email + password sign in form
- Magic link option ("Send me a login link")
- On success → redirect to `/dashboard`
- Show error messages on failure

Key Supabase calls:
```typescript
const supabase = createClient()

// Email + password
await supabase.auth.signInWithPassword({ email, password })

// Magic link
await supabase.auth.signInWithOtp({ email })

// Sign up
await supabase.auth.signUp({ email, password })
```

### Route protection

Create `frontend/app/(app)/layout.tsx`:
```typescript
// Check session on every render
// If no session → redirect to /login
// Use supabase.auth.getSession() for this
```

### Backend JWT middleware

Create `backend/auth.py`:

```python
from fastapi import HTTPException, Security
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from supabase import create_client
import os

security = HTTPBearer()
supabase = create_client(os.getenv("SUPABASE_URL"), os.getenv("SUPABASE_SERVICE_KEY"))

async def get_current_user(credentials: HTTPAuthorizationCredentials = Security(security)):
    token = credentials.credentials
    try:
        # Verify token with Supabase
        user = supabase.auth.get_user(token)
        if not user or not user.user:
            raise HTTPException(status_code=401, detail="Invalid token")
        return user.user
    except Exception:
        raise HTTPException(status_code=401, detail="Invalid or expired token")
```

Add to `backend/main.py`:

```python
from auth import get_current_user
from fastapi import Depends

@app.get("/api/auth/me")
async def get_me(user=Depends(get_current_user)):
    return {"id": str(user.id), "email": user.email}
```

### Backend API client

Create `frontend/lib/api.ts`:

```typescript
const API_URL = process.env.NEXT_PUBLIC_API_URL

async function apiFetch(path: string, options: RequestInit = {}) {
  const supabase = createClient()
  const { data: { session } } = await supabase.auth.getSession()
  const token = session?.access_token

  const res = await fetch(`${API_URL}${path}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.headers,
    },
  })

  if (!res.ok) {
    const error = await res.json().catch(() => ({}))
    throw new Error(error.detail || `API error ${res.status}`)
  }

  return res.json()
}

export const api = {
  get: (path: string) => apiFetch(path),
  post: (path: string, body: unknown) => apiFetch(path, { method: 'POST', body: JSON.stringify(body) }),
  patch: (path: string, body: unknown) => apiFetch(path, { method: 'PATCH', body: JSON.stringify(body) }),
}
```

### ✅ MOD-01 Complete When:
- User can sign up with email + password
- User can sign in and is redirected to `/dashboard`
- Visiting `/dashboard` without a session redirects to `/login`
- `GET /api/auth/me` returns user info when called with a valid token
- `GET /api/auth/me` returns 401 with no token or an invalid token

---

## MOD-02 — Brands

**Goal:** Internal team can create brand profiles and see them listed on the dashboard.

**Estimated time:** 2 days

### Backend — Brand routes

Add to `backend/main.py` (or split into `modules/brands.py` and import):

```python
from fastapi import Depends, HTTPException
from pydantic import BaseModel
from typing import Optional
import uuid

class BrandCreate(BaseModel):
    name: str
    domain: str
    context: dict = {}
    filter_config: dict = {}

class BrandUpdate(BaseModel):
    name: Optional[str] = None
    domain: Optional[str] = None
    context: Optional[dict] = None
    filter_config: Optional[dict] = None

@app.get("/api/brands")
async def list_brands(user=Depends(get_current_user)):
    result = supabase.table("brands").select("*").order("created_at", desc=True).execute()
    return result.data

@app.post("/api/brands", status_code=201)
async def create_brand(brand: BrandCreate, user=Depends(get_current_user)):
    result = supabase.table("brands").insert({
        "name": brand.name,
        "domain": brand.domain,
        "context": brand.context,
        "filter_config": brand.filter_config,
        "created_by": str(user.id),
    }).execute()
    return result.data[0]

@app.get("/api/brands/{brand_id}")
async def get_brand(brand_id: str, user=Depends(get_current_user)):
    result = supabase.table("brands").select("*").eq("id", brand_id).single().execute()
    if not result.data:
        raise HTTPException(status_code=404, detail="Brand not found")
    return result.data

@app.patch("/api/brands/{brand_id}")
async def update_brand(brand_id: str, updates: BrandUpdate, user=Depends(get_current_user)):
    update_data = {k: v for k, v in updates.model_dump().items() if v is not None}
    update_data["updated_at"] = "now()"
    result = supabase.table("brands").update(update_data).eq("id", brand_id).execute()
    return result.data[0]
```

### Frontend — Dashboard page

`frontend/app/(app)/dashboard/page.tsx`:
- Fetch brands from `GET /api/brands` on load
- Display each brand as a card: name, domain, created date
- "Create Brand" button → opens modal
- Clicking a brand card → navigates to `/brands/{id}`

### Frontend — Brand creation modal

Fields to collect (use these placeholders until client PDF arrives):
- **Brand Name** (text input, required)
- **Domain** (text input, required, e.g. `acmecorp.com`)
- **Industry** (text input)
- **Target Audience** (textarea)
- **Content Topics** (textarea, what kind of content do their ideal influencers create?)
- **Brand Description** (textarea)
- **Competitor Names** (text input, comma separated)
- **Tone/Style** (text input, e.g. "Professional but approachable")

Filter config fields:
- **Min Followers** (number input, default 1000)
- **Max Followers** (number input, default 100000)
- **Locations to Include** (text input, comma separated)
- **Locations to Exclude** (text input, comma separated)
- **Required Keywords** (text input, comma separated)
- **Excluded Keywords** (text input, comma separated)
- **Custom LLM Instructions** (textarea, e.g. "Exclude profiles that appear to be India-based")

On submit → `POST /api/brands` → close modal → refresh brand list.

### Frontend — Brand work area (shell)

`frontend/app/(app)/brands/[id]/page.tsx`:
- Fetch brand details from `GET /api/brands/{id}`
- Show brand name and domain as heading
- Platform selector (LinkedIn only active, others greyed out)
- "Find Influencers" button (wired up in MOD-03)
- Empty influencer state: "No influencers discovered yet. Click Find to start."

### ✅ MOD-02 Complete When:
- Can create a brand with all fields — verify row appears in Supabase table editor
- Dashboard lists all brands
- Clicking a brand goes to its work area
- Work area shows brand name and the Find button (non-functional yet)

---

## MOD-03 — Job System

**Goal:** Clicking "Find Influencers" creates a job. The JobRunner picks it up. Frontend polls and shows progress.

**Estimated time:** 1 day

**Test this module with a dummy job (sleep 30 seconds then complete) before adding real Phase logic.**

### Backend — Job routes

```python
class DiscoverRequest(BaseModel):
    platform: str = "linkedin"

@app.post("/api/brands/{brand_id}/discover", status_code=201)
async def start_discovery(brand_id: str, request: DiscoverRequest, user=Depends(get_current_user)):
    # Check if a job is already running for this brand
    existing = supabase.table("jobs")\
        .select("id")\
        .eq("brand_id", brand_id)\
        .in_("status", ["pending", "running"])\
        .execute()
    if existing.data:
        raise HTTPException(status_code=409, detail="A discovery job is already running for this brand")

    # Create new pending job
    result = supabase.table("jobs").insert({
        "brand_id": brand_id,
        "platform": request.platform,
        "status": "pending",
    }).execute()

    job = result.data[0]
    return {"job_id": job["id"], "status": "pending"}

@app.get("/api/jobs/{job_id}")
async def get_job_status(job_id: str, user=Depends(get_current_user)):
    result = supabase.table("jobs").select("*").eq("id", job_id).single().execute()
    if not result.data:
        raise HTTPException(status_code=404, detail="Job not found")
    return result.data
```

### Backend — JobRunner (job_runner.py)

Replace the placeholder with real logic:

```python
import time
import os
from dotenv import load_dotenv
from supabase import create_client

load_dotenv()

supabase = create_client(os.getenv("SUPABASE_URL"), os.getenv("SUPABASE_SERVICE_KEY"))

def run_job(job: dict):
    job_id = job["id"]
    brand_id = job["brand_id"]
    print(f"[JobRunner] Starting job {job_id} for brand {brand_id}")

    try:
        # Fetch brand details
        brand_result = supabase.table("brands").select("*").eq("id", brand_id).single().execute()
        brand = brand_result.data

        # ---- PHASE 1 ----
        supabase.table("jobs").update({"current_phase": 1}).eq("id", job_id).execute()
        from modules.discovery import run_phase1
        phase1_count = run_phase1(job_id, brand, supabase)

        # ---- PHASE 2 ----
        supabase.table("jobs").update({"current_phase": 2, "phase1_count": phase1_count}).eq("id", job_id).execute()
        from modules.enrichment import run_phase2
        phase2_count = run_phase2(job_id, brand_id, supabase)

        # ---- PHASE 3 ----
        supabase.table("jobs").update({"current_phase": 3, "phase2_count": phase2_count}).eq("id", job_id).execute()
        from modules.filtering import run_phase3
        phase3_count = run_phase3(job_id, brand_id, brand["filter_config"], supabase)

        # Complete
        supabase.table("jobs").update({
            "status": "completed",
            "phase3_count": phase3_count,
            "completed_at": "now()",
        }).eq("id", job_id).execute()
        print(f"[JobRunner] Job {job_id} completed. {phase3_count} influencers passed all filters.")

    except Exception as e:
        print(f"[JobRunner] Job {job_id} failed: {e}")
        supabase.table("jobs").update({
            "status": "failed",
            "error_message": str(e),
        }).eq("id", job_id).execute()

def main():
    print("[JobRunner] Started. Polling every 5 seconds...")
    while True:
        try:
            # Pick up one pending job at a time
            result = supabase.table("jobs")\
                .select("*")\
                .eq("status", "pending")\
                .order("created_at")\
                .limit(1)\
                .execute()

            if result.data:
                job = result.data[0]
                # Immediately mark as running to prevent double-pickup
                supabase.table("jobs").update({
                    "status": "running",
                    "started_at": "now()",
                }).eq("id", job["id"]).execute()
                run_job(job)

        except Exception as e:
            print(f"[JobRunner] Loop error: {e}")

        time.sleep(int(os.getenv("JOB_POLL_INTERVAL_SECONDS", 5)))

if __name__ == "__main__":
    main()
```

**For testing MOD-03:** Temporarily replace `run_phase1/2/3` calls in `run_job` with `time.sleep(10)` to simulate a long-running job. Add real module calls in MOD-04/05/06.

### Frontend — Polling logic

In `frontend/app/(app)/brands/[id]/page.tsx`:

```typescript
const [jobId, setJobId] = useState<string | null>(null)
const [jobStatus, setJobStatus] = useState<any>(null)

// Trigger discovery
async function handleFindInfluencers() {
  const result = await api.post(`/api/brands/${id}/discover`, { platform: 'linkedin' })
  setJobId(result.job_id)
}

// Poll every 2 seconds when jobId exists
useEffect(() => {
  if (!jobId) return
  const interval = setInterval(async () => {
    const status = await api.get(`/api/jobs/${jobId}`)
    setJobStatus(status)
    if (status.status === 'completed' || status.status === 'failed') {
      clearInterval(interval)
    }
  }, 2000)
  return () => clearInterval(interval)
}, [jobId])
```

### Frontend — Progress UI

Show while job is running:
- Current phase: "Phase 1 of 3 — Discovering profiles..."
- Counts: "847 profiles found" / "312 enriched" / "89 passed filters"
- A simple progress indicator (spinner or progress bar)
- Message: "You can close this tab and come back later."

Show when complete:
- "Discovery complete — 89 influencers ready for review"
- Load influencer list automatically

### ✅ MOD-03 Complete When:
- Clicking "Find Influencers" creates a pending job (verify in DB)
- JobRunner picks it up within 5 seconds (check terminal logs)
- Job status changes to running then completed (verify in DB)
- Frontend progress UI updates in real time
- Test works end-to-end with the dummy sleep job

---

## MOD-04 — Discovery (Phase 1)

**Goal:** Phase 1 generates LLM search queries, calls Google Custom Search, collects LinkedIn profile URLs.

**Estimated time:** 2 days

**Important:** Use small query counts (5–10) during development to stay within Google's 100 free queries/day limit.

### Google Custom Search setup

1. Go to console.cloud.google.com
2. Create a project → Enable "Custom Search API"
3. Create an API key → add to `GOOGLE_API_KEY`
4. Go to programmablesearchengine.google.com
5. Create a search engine → set it to search the entire web
6. Copy the Search Engine ID → add to `GOOGLE_SEARCH_ENGINE_ID`

### Create `backend/modules/discovery.py`

```python
import os
import re
import httpx
from openai import OpenAI

openai_client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

LINKEDIN_PROFILE_PATTERN = re.compile(
    r'https?://(www\.)?linkedin\.com/in/[a-zA-Z0-9\-_%]+/?'
)

def generate_search_queries(brand: dict) -> list[str]:
    """Use LLM to generate targeted search queries for finding LinkedIn influencers."""
    context = brand.get("context", {})
    filter_config = brand.get("filter_config", {})

    prompt = f"""You are helping find LinkedIn influencers for a brand.

Brand details:
- Name: {context.get('brand_name', 'Unknown')}
- Industry: {context.get('industry', 'Unknown')}
- Target audience: {context.get('target_audience', 'Unknown')}
- Content topics: {context.get('content_topics', 'Unknown')}
- Brand description: {context.get('brand_description', '')}

Generate 20 different Google search queries to find LinkedIn profiles of people who:
1. Create content in this brand's industry/niche
2. Would likely be interested in or have experience with this brand's topics
3. Are real individuals (not company pages)

Each query should use the format: site:linkedin.com/in/ [relevant keywords]
Vary the queries — use different keyword combinations, perspectives, and angles.

Return ONLY a JSON array of query strings, nothing else.
Example: ["site:linkedin.com/in/ B2B SaaS marketing", "site:linkedin.com/in/ demand generation expert"]"""

    response = openai_client.chat.completions.create(
        model=os.getenv("LLM_MODEL", "gpt-4o-mini"),
        messages=[{"role": "user", "content": prompt}],
        response_format={"type": "json_object"},
        max_tokens=1000,
    )

    import json
    result = json.loads(response.choices[0].message.content)
    # Handle both {"queries": [...]} and [...] formats
    if isinstance(result, list):
        return result
    return result.get("queries", result.get("results", []))


def google_search(query: str, pages: int = 3) -> list[str]:
    """Call Google Custom Search API and return all URLs found."""
    api_key = os.getenv("GOOGLE_API_KEY")
    engine_id = os.getenv("GOOGLE_SEARCH_ENGINE_ID")
    urls = []

    for page in range(pages):
        start = page * 10 + 1
        try:
            response = httpx.get(
                "https://www.googleapis.com/customsearch/v1",
                params={
                    "key": api_key,
                    "cx": engine_id,
                    "q": query,
                    "start": start,
                    "num": 10,
                },
                timeout=10,
            )
            response.raise_for_status()
            data = response.json()
            items = data.get("items", [])
            urls.extend([item["link"] for item in items])
        except Exception as e:
            print(f"[Discovery] Google search error for query '{query}': {e}")
            break

    return urls


def is_linkedin_profile(url: str) -> bool:
    """Return True only for individual LinkedIn profile URLs."""
    return bool(LINKEDIN_PROFILE_PATTERN.match(url)) and \
           "/company/" not in url and \
           "/school/" not in url and \
           "/posts/" not in url


def run_phase1(job_id: str, brand: dict, supabase) -> int:
    """
    Phase 1: Generate queries → search Google → collect LinkedIn profile URLs → save to DB.
    Returns the number of profile URLs saved.
    """
    brand_id = brand["id"]
    print(f"[Phase1] Generating search queries for brand {brand_id}...")

    queries = generate_search_queries(brand)
    print(f"[Phase1] Generated {len(queries)} queries")

    all_urls = set()
    for i, query in enumerate(queries):
        print(f"[Phase1] Searching query {i+1}/{len(queries)}: {query[:60]}...")
        urls = google_search(query, pages=3)
        all_urls.update(urls)

    # Filter to LinkedIn profiles only
    profile_urls = [url for url in all_urls if is_linkedin_profile(url)]
    print(f"[Phase1] Found {len(profile_urls)} unique LinkedIn profile URLs")

    # Bulk insert into influencers table (ignore duplicates)
    if profile_urls:
        rows = [
            {
                "brand_id": brand_id,
                "job_id": job_id,
                "platform": "linkedin",
                "profile_url": url,
            }
            for url in profile_urls
        ]
        # Insert in batches of 100
        for i in range(0, len(rows), 100):
            batch = rows[i:i+100]
            supabase.table("influencers").upsert(
                batch,
                on_conflict="brand_id,profile_url"
            ).execute()

    return len(profile_urls)
```

### ✅ MOD-04 Complete When:
- Running a discovery job with a real brand populates the `influencers` table with LinkedIn URLs
- No company pages or post URLs make it through
- Duplicate URLs across queries are deduplicated
- Progress shows correct phase1_count in the frontend
- Google API calls don't exceed 100/day during testing (use 5 queries max in dev)

---

## MOD-05 — Enrichment (Phase 2)

**Goal:** Visit each LinkedIn profile URL with Playwright, extract profile data, store in DB.

**Estimated time:** 3 days

**This is the highest-risk module. LinkedIn actively blocks automated scraping.**
**On Day 1 of this module, test Playwright against LinkedIn BEFORE writing any other code.**
**If public profiles show limited data, you may need to inject a LinkedIn session cookie.**

### Critical Playwright flags for Docker/Railway

Always launch Playwright with these flags inside a container:

```python
browser = playwright.chromium.launch(
    headless=True,
    args=[
        "--no-sandbox",
        "--disable-setuid-sandbox",
        "--disable-dev-shm-usage",
        "--disable-gpu",
    ]
)
```

### Create `backend/modules/enrichment.py`

```python
import asyncio
import random
import time
from playwright.sync_api import sync_playwright

def extract_profile_data(page) -> dict:
    """
    Extract all available data from a LinkedIn profile page.
    All fields are optional — return None if not found, never crash.
    """
    data = {}

    try:
        # Name
        name_el = page.query_selector("h1")
        data["name"] = name_el.inner_text().strip() if name_el else None
    except:
        data["name"] = None

    try:
        # Headline
        headline_el = page.query_selector(".text-body-medium.break-words")
        data["headline"] = headline_el.inner_text().strip() if headline_el else None
    except:
        data["headline"] = None

    try:
        # Location
        location_el = page.query_selector(".text-body-small.inline.t-black--light.break-words")
        data["location"] = location_el.inner_text().strip() if location_el else None
    except:
        data["location"] = None

    try:
        # Follower/connection count
        # LinkedIn shows "X followers" or "X connections" in different places
        follower_els = page.query_selector_all("span.t-bold")
        for el in follower_els:
            text = el.inner_text()
            if "follower" in text.lower() or "connection" in text.lower():
                # Extract number — handle "1,234 followers"
                import re
                nums = re.findall(r'[\d,]+', text)
                if nums:
                    data["follower_count"] = int(nums[0].replace(",", ""))
                    break
    except:
        data["follower_count"] = None

    try:
        # About/bio section
        about_el = page.query_selector("#about ~ div .full-width span[aria-hidden='true']")
        data["bio"] = about_el.inner_text().strip() if about_el else None
    except:
        data["bio"] = None

    try:
        # Email — look for email pattern in the entire page text
        import re
        page_text = page.inner_text("body")
        emails = re.findall(r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b', page_text)
        # Exclude LinkedIn's own emails
        emails = [e for e in emails if "linkedin.com" not in e]
        data["email"] = emails[0] if emails else None
    except:
        data["email"] = None

    return data


def run_phase2(job_id: str, brand_id: str, supabase) -> int:
    """
    Phase 2: Visit each profile URL, extract data, update DB.
    Returns the number of profiles successfully enriched.
    """
    # Get all profiles for this job that haven't been enriched yet
    result = supabase.table("influencers")\
        .select("id, profile_url")\
        .eq("job_id", job_id)\
        .is_("name", "null")\
        .execute()

    profiles = result.data
    print(f"[Phase2] Enriching {len(profiles)} profiles...")

    enriched_count = 0

    with sync_playwright() as playwright:
        browser = playwright.chromium.launch(
            headless=True,
            args=[
                "--no-sandbox",
                "--disable-setuid-sandbox",
                "--disable-dev-shm-usage",
                "--disable-gpu",
            ]
        )
        context = browser.new_context(
            user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
        )
        page = context.new_page()

        for i, profile in enumerate(profiles):
            try:
                print(f"[Phase2] Visiting profile {i+1}/{len(profiles)}: {profile['profile_url']}")

                page.goto(profile["profile_url"], wait_until="domcontentloaded", timeout=15000)
                page.wait_for_timeout(2000)  # Wait for dynamic content

                # Extract data
                data = extract_profile_data(page)

                # Update the influencer row
                supabase.table("influencers").update({
                    "raw_data": data,
                    "name": data.get("name"),
                    "headline": data.get("headline"),
                    "location": data.get("location"),
                    "follower_count": data.get("follower_count"),
                    "email": data.get("email"),
                }).eq("id", profile["id"]).execute()

                enriched_count += 1

                # Update job progress every 10 profiles
                if enriched_count % 10 == 0:
                    supabase.table("jobs").update({
                        "phase2_count": enriched_count
                    }).eq("id", job_id).execute()

            except Exception as e:
                print(f"[Phase2] Error on profile {profile['profile_url']}: {e}")
                # Continue to next profile — never crash the whole job for one bad URL
                continue

            # Rate limiting — random delay between requests
            time.sleep(random.uniform(1.5, 3.0))

        browser.close()

    # Final progress update
    supabase.table("jobs").update({"phase2_count": enriched_count}).eq("id", job_id).execute()
    print(f"[Phase2] Enriched {enriched_count} profiles")
    return enriched_count
```

### LinkedIn blocking — what to do

If LinkedIn redirects to the login page or shows a CAPTCHA, you have two options:

**Option A (try first):** Add a longer wait and check if you're being redirected:
```python
page.goto(url, wait_until="networkidle", timeout=20000)
if "linkedin.com/login" in page.url or "linkedin.com/authwall" in page.url:
    print(f"[Phase2] Blocked on {url} — skipping")
    continue
```

**Option B (if Option A fails):** Inject a LinkedIn session cookie. Log into LinkedIn in a real browser, copy the `li_at` cookie value, and add it:
```python
context = browser.new_context()
context.add_cookies([{
    "name": "li_at",
    "value": os.getenv("LINKEDIN_SESSION_COOKIE"),
    "domain": ".linkedin.com",
    "path": "/",
}])
```
Add `LINKEDIN_SESSION_COOKIE` to your `.env`.

### ✅ MOD-05 Complete When:
- Running a full job populates `name`, `headline`, `location`, `follower_count` on influencer rows
- `raw_data` JSONB column contains the extracted data
- The enricher handles errors gracefully (one failed profile doesn't kill the job)
- `phase2_count` updates in real time and the frontend shows it
- Works inside the Docker container on Railway (not just locally)

---

## MOD-06 — Filtering (Phase 3)

**Goal:** Apply brand filter criteria to enriched profiles. Cheapest filters first. Mark passing profiles.

**Estimated time:** 1 day

### Create `backend/modules/filtering.py`

```python
import os
import json
from openai import OpenAI

openai_client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

def run_phase3(job_id: str, brand_id: str, filter_config: dict, supabase) -> int:
    """
    Phase 3: Apply filters sequentially, cheapest first.
    Returns count of profiles that passed all filters.
    """
    print(f"[Phase3] Starting filtering for job {job_id}")

    # Start with all enriched profiles for this job
    # Build query progressively — each filter narrows the pool
    query = supabase.table("influencers").select("id, name, headline, location, follower_count, raw_data")\
        .eq("job_id", job_id)

    # ---- FILTER 1: Follower count (cheapest — SQL) ----
    follower_min = filter_config.get("follower_min")
    follower_max = filter_config.get("follower_max")

    if follower_min:
        query = query.gte("follower_count", follower_min)
    if follower_max:
        query = query.lte("follower_count", follower_max)

    result = query.execute()
    profiles = result.data
    print(f"[Phase3] After follower filter: {len(profiles)} profiles")

    # ---- FILTER 2: Location (SQL) ----
    locations_include = filter_config.get("locations_include", [])
    locations_exclude = filter_config.get("locations_exclude", [])

    if locations_include:
        profiles = [
            p for p in profiles
            if p.get("location") and
            any(loc.lower() in p["location"].lower() for loc in locations_include)
        ]
        print(f"[Phase3] After location include filter: {len(profiles)} profiles")

    if locations_exclude:
        profiles = [
            p for p in profiles
            if not p.get("location") or
            not any(loc.lower() in p["location"].lower() for loc in locations_exclude)
        ]
        print(f"[Phase3] After location exclude filter: {len(profiles)} profiles")

    # ---- FILTER 3: Keyword matching (in-memory) ----
    keywords_required = filter_config.get("keywords_required", [])
    keywords_excluded = filter_config.get("keywords_excluded", [])

    if keywords_required or keywords_excluded:
        def profile_text(p):
            return f"{p.get('name', '')} {p.get('headline', '')} {p.get('raw_data', {}).get('bio', '')}".lower()

        if keywords_required:
            profiles = [
                p for p in profiles
                if all(kw.lower() in profile_text(p) for kw in keywords_required)
            ]
            print(f"[Phase3] After keyword required filter: {len(profiles)} profiles")

        if keywords_excluded:
            profiles = [
                p for p in profiles
                if not any(kw.lower() in profile_text(p) for kw in keywords_excluded)
            ]
            print(f"[Phase3] After keyword exclude filter: {len(profiles)} profiles")

    # ---- FILTER 4: LLM filter (most expensive — runs last) ----
    llm_instructions = filter_config.get("llm_instructions", "").strip()

    if llm_instructions and profiles:
        print(f"[Phase3] Running LLM filter on {len(profiles)} profiles...")
        passing_ids = []

        for profile in profiles:
            try:
                prompt = f"""You are evaluating a LinkedIn influencer profile for a brand.

Brand filter instructions: {llm_instructions}

Profile:
- Name: {profile.get('name')}
- Headline: {profile.get('headline')}
- Location: {profile.get('location')}
- Bio: {profile.get('raw_data', {}).get('bio', 'Not available')}

Does this profile PASS or FAIL the filter instructions?
Respond with ONLY valid JSON: {{"pass": true/false, "reason": "brief reason"}}"""

                response = openai_client.chat.completions.create(
                    model=os.getenv("LLM_MODEL", "gpt-4o-mini"),
                    messages=[{"role": "user", "content": prompt}],
                    response_format={"type": "json_object"},
                    max_tokens=100,
                )

                result_json = json.loads(response.choices[0].message.content)
                if result_json.get("pass", False):
                    passing_ids.append(profile["id"])

            except Exception as e:
                print(f"[Phase3] LLM filter error on profile {profile['id']}: {e}")
                # On error, include the profile (fail safe)
                passing_ids.append(profile["id"])

        profiles = [p for p in profiles if p["id"] in passing_ids]
        print(f"[Phase3] After LLM filter: {len(profiles)} profiles")

    # ---- Mark passing profiles ----
    if profiles:
        passing_ids = [p["id"] for p in profiles]
        # Update in batches
        for i in range(0, len(passing_ids), 50):
            batch = passing_ids[i:i+50]
            supabase.table("influencers")\
                .update({"phase3_passed": True})\
                .in_("id", batch)\
                .execute()

    print(f"[Phase3] {len(profiles)} profiles passed all filters")
    return len(profiles)
```

### ✅ MOD-06 Complete When:
- After a full job run, `phase3_passed = true` is set on profiles that meet all criteria
- Profiles that fail filters have `phase3_passed = false`
- Programmatic filters (follower count, location) correctly narrow the pool
- LLM filter only runs on what remains after programmatic filters
- `phase3_count` shows correct number in frontend progress UI

---

## MOD-07 — Review + Share

**Goal:** Internal team can review influencers. Clients can review via a public share link.

**Estimated time:** 1 day

### Backend — Influencer review routes

```python
@app.get("/api/brands/{brand_id}/influencers")
async def get_influencers(brand_id: str, status: str = None, user=Depends(get_current_user)):
    query = supabase.table("influencers")\
        .select("*")\
        .eq("brand_id", brand_id)\
        .eq("phase3_passed", True)\
        .order("created_at")

    if status:
        query = query.eq("review_status", status)

    result = query.execute()
    # Group by review_status
    all_influencers = result.data
    return {
        "unreviewed": [i for i in all_influencers if i["review_status"] == "unreviewed"],
        "approved": [i for i in all_influencers if i["review_status"] == "approved"],
        "rejected": [i for i in all_influencers if i["review_status"] == "rejected"],
    }

class ReviewUpdate(BaseModel):
    review_status: str  # approved | rejected | unreviewed

@app.patch("/api/influencers/{influencer_id}/review")
async def review_influencer(influencer_id: str, update: ReviewUpdate, user=Depends(get_current_user)):
    if update.review_status not in ["approved", "rejected", "unreviewed"]:
        raise HTTPException(status_code=400, detail="Invalid review_status")
    result = supabase.table("influencers").update({
        "review_status": update.review_status,
        "reviewed_by": "internal",
    }).eq("id", influencer_id).execute()
    return result.data[0]
```

### Backend — Share link routes

```python
@app.post("/api/brands/{brand_id}/share")
async def create_share_link(brand_id: str, user=Depends(get_current_user)):
    # Check if active share link exists
    existing = supabase.table("share_links")\
        .select("*")\
        .eq("brand_id", brand_id)\
        .eq("is_active", True)\
        .execute()

    if existing.data:
        token = existing.data[0]["token"]
    else:
        result = supabase.table("share_links").insert({
            "brand_id": brand_id,
            "created_by": str(user.id),
        }).execute()
        token = result.data[0]["token"]

    base_url = "https://app.brandrep.io"
    return {"url": f"{base_url}/review/{token}", "token": token}

# PUBLIC endpoint — no auth required
@app.get("/api/share/{token}/influencers")
async def get_shared_influencers(token: str):
    # Validate token
    link_result = supabase.table("share_links")\
        .select("brand_id")\
        .eq("token", token)\
        .eq("is_active", True)\
        .execute()

    if not link_result.data:
        raise HTTPException(status_code=404, detail="Share link not found or inactive")

    brand_id = link_result.data[0]["brand_id"]

    result = supabase.table("influencers")\
        .select("*")\
        .eq("brand_id", brand_id)\
        .eq("phase3_passed", True)\
        .order("created_at")\
        .execute()

    all_influencers = result.data
    return {
        "unreviewed": [i for i in all_influencers if i["review_status"] == "unreviewed"],
        "approved": [i for i in all_influencers if i["review_status"] == "approved"],
        "rejected": [i for i in all_influencers if i["review_status"] == "rejected"],
    }

# PUBLIC endpoint — no auth required
@app.patch("/api/share/{token}/influencers/{influencer_id}/review")
async def review_shared_influencer(token: str, influencer_id: str, update: ReviewUpdate):
    # Validate token
    link_result = supabase.table("share_links")\
        .select("brand_id")\
        .eq("token", token)\
        .eq("is_active", True)\
        .execute()

    if not link_result.data:
        raise HTTPException(status_code=404, detail="Share link not found")

    brand_id = link_result.data[0]["brand_id"]

    # Verify influencer belongs to this brand (security check)
    influencer = supabase.table("influencers")\
        .select("id")\
        .eq("id", influencer_id)\
        .eq("brand_id", brand_id)\
        .execute()

    if not influencer.data:
        raise HTTPException(status_code=403, detail="Influencer not found in this brand")

    if update.review_status not in ["approved", "rejected", "unreviewed"]:
        raise HTTPException(status_code=400, detail="Invalid review_status")

    result = supabase.table("influencers").update({
        "review_status": update.review_status,
        "reviewed_by": "client",
    }).eq("id", influencer_id).execute()
    return result.data[0]
```

### Frontend — Review board

`frontend/app/(app)/brands/[id]/page.tsx` (add after job completion):

Display three columns:
1. **Unreviewed** — each card has Approve (✓) and Reject (✗) buttons
2. **Approved** — green header, cards show profile info
3. **Rejected** — red header, no action buttons

Each influencer card shows:
- Name and headline
- Location
- Follower count
- LinkedIn profile URL (opens in new tab)
- Email (if available)

### Frontend — Public review page

`frontend/app/review/[token]/page.tsx`:
- No authentication check — this page is public
- Fetch `GET /api/share/{token}/influencers` on load
- Same three-column layout as the internal review board
- Same accept/reject functionality using the public PATCH endpoint
- No navigation to the rest of the app

### Frontend — Share button

In the brand work area, add a "Share" button that:
- Calls `POST /api/brands/{id}/share`
- Copies the returned URL to clipboard
- Shows "Link copied!" confirmation

### ✅ MOD-07 Complete When:
- Internal team can accept/reject influencers and status updates in DB
- Three-column review board shows the correct profiles in each column
- Share button generates a URL and copies it to clipboard
- Public review page loads without authentication
- Client can accept/reject via the public URL and it updates the DB
- Influencer cannot be manipulated via a share link from a different brand

---

## Testing Checklist — Full End-to-End

Before calling V1 complete, confirm all of these work on the deployed Railway + Vercel URLs (not just localhost):

- [ ] Sign up with a new email address
- [ ] Sign in with email + password
- [ ] Magic link sign in
- [ ] Create a brand with all fields filled
- [ ] Dashboard shows the brand
- [ ] Click brand → goes to work area
- [ ] Click "Find Influencers" → job created (check DB)
- [ ] JobRunner picks up job within 5 seconds (check Railway logs)
- [ ] Phase 1 progress updates in the UI
- [ ] Phase 2 progress updates in the UI
- [ ] Phase 3 completes and influencers appear in the review board
- [ ] Internal team can approve an influencer
- [ ] Internal team can reject an influencer
- [ ] Approved/rejected influencers move to the correct column
- [ ] Share button generates a URL
- [ ] Opening the share URL without being logged in works
- [ ] Client can approve/reject via share URL
- [ ] Client actions reflect immediately in the internal view

---

## Common Errors and Fixes

### `CORS error` in browser console
Add the frontend URL to `ALLOWED_ORIGINS` in Railway env vars. Restart the Railway service.

### `401 Unauthorized` from backend
The JWT token is missing or expired. Check that `api.ts` is correctly attaching `Authorization: Bearer <token>` to every request.

### `Playwright: Browser not found`
The Docker image didn't install Playwright correctly. Make sure `RUN playwright install chromium --with-deps` is in the Dockerfile and rebuild the image.

### `No-sandbox` error in Docker
Add these args to the Playwright browser launch: `--no-sandbox --disable-setuid-sandbox --disable-dev-shm-usage`

### JobRunner not picking up jobs
Check that `job_runner.py` is actually running inside the container. Check Railway logs — you should see `[JobRunner] tick` every 5 seconds. If not, the CMD in Dockerfile isn't starting both processes.

### LinkedIn showing login wall
See MOD-05 section on LinkedIn blocking. Try the `li_at` session cookie approach.

### Supabase `duplicate key value` error on influencer insert
This is expected — the `upsert` with `on_conflict="brand_id,profile_url"` handles this. If you're seeing it as a crash, make sure you're using `.upsert()` not `.insert()`.

### Google API `quota exceeded`
You've hit the 100 free queries/day limit. Wait until tomorrow or add a billing account to Google Cloud for $5/1000 queries.

---

## Deployment Checklist

### Every backend change:
1. `docker build -t brandrep-backend .`
2. Test locally: `docker run -p 8000:8000 --env-file .env brandrep-backend`
3. Push to GitHub
4. Redeploy on Railway (manual: click Redeploy in Railway dashboard)

### Every frontend change:
1. Push to GitHub
2. Vercel auto-deploys (no action needed)

---

*Last updated: 22 March 2025*
*This document covers BrandRep.io V1 scope only.*
