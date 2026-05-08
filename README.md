# HealthCareAI (MediNotes Pro)

HealthCareAI is a Next.js + FastAPI app for clinicians to turn consultation notes into:
- a professional clinical summary,
- doctor action items, and
- a patient-friendly follow-up email.

The frontend uses Clerk for authentication and the backend verifies Clerk JWTs before generating content via the OpenAI SDK (Azure Inference endpoint).

## Tech Stack

- **Frontend:** Next.js (Pages Router), React, Tailwind CSS, Clerk, `@microsoft/fetch-event-source`
- **Backend:** FastAPI, `fastapi-clerk-auth`, OpenAI Python SDK
- **Streaming:** Server-Sent Events (SSE) from backend to UI

## Project Structure

- `pages/index.tsx` - landing page with auth-aware CTA
- `pages/product.tsx` - protected consultation workflow UI
- `pages/_app.tsx` - `ClerkProvider` setup
- `api/index.py` - FastAPI app and `/api` streaming endpoint
- `requirements.txt` - Python backend dependencies

## Environment Variables

Create these environment variables before running:

### Frontend (`.env.local`)

- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
- `CLERK_SECRET_KEY`

### Backend (`api` runtime)

- `CLERK_JWKS_URL` - Clerk JWKS endpoint used for token verification
- `GITHUB_TOKEN` - token used by OpenAI client for Azure Inference API access

## Run Locally

### 1) Install frontend deps

```bash
npm install
```

### 2) Install backend deps

```bash
python -m pip install -r requirements.txt
```

### 3) Start frontend

```bash
npm run dev
```

### 4) Start backend

```bash
uvicorn api.index:app --reload --port 8000
```

Open [http://localhost:3000](http://localhost:3000).

## How It Works

1. User signs in with Clerk.
2. User submits consultation notes in `pages/product.tsx`.
3. Frontend gets a Clerk JWT with `getToken()` and sends it as `Authorization: Bearer <token>`.
4. FastAPI verifies the JWT (`fastapi-clerk-auth`) and streams model output from OpenAI.
5. UI renders streamed markdown in real time.

## Clerk Compatibility Note

This project currently uses `@clerk/nextjs@7.3.2`.  
In this version, `SignedIn`, `SignedOut`, and `Protect` are not exported from `@clerk/nextjs` for this setup, so auth-aware UI is implemented with:

- `useAuth()` (`isSignedIn`) and
- `ClerkLoaded` / `ClerkLoading`

## Scripts

- `npm run dev` - start Next.js dev server
- `npm run build` - build production frontend
- `npm run start` - start production frontend
- `npm run lint` - run ESLint
