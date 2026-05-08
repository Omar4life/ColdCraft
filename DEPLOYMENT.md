# ColdCraft — Vercel Deployment Guide

ColdCraft is a full-stack app. The **frontend** (React + Vite) deploys easily to Vercel as a static site. The **backend** (Express + PostgreSQL) needs a Node.js-capable host — Railway or Render work well and both have free tiers.

---

## Step 1 — Deploy the backend (Railway or Render)

### Option A: Railway

1. Go to [railway.app](https://railway.app) and create a new project.
2. Connect your GitHub repo (or use the Railway CLI to deploy from this zip).
3. Set the root directory to `artifacts/api-server`.
4. Set the build command: `pnpm install && pnpm run build`
5. Set the start command: `node dist/index.mjs`
6. Add a PostgreSQL plugin inside Railway — it will auto-inject `DATABASE_URL`.
7. Add these environment variables in Railway:
   - `NODE_ENV=production`
   - `SESSION_SECRET=<random 32-char string>`
   - `CLERK_SECRET_KEY=<from your Clerk dashboard>`
   - `CLERK_PUBLISHABLE_KEY=<from your Clerk dashboard>`
   - `OPENAI_API_KEY=<your OpenAI API key>`
   - `PORT=8080`

**Important:** Before deploying, update `artifacts/api-server/src/routes/emails.ts`:
- Replace the import `import { openai } from "@workspace/integrations-openai-ai-server";`
- With:
  ```ts
  import OpenAI from "openai";
  const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
  ```
- Then run `pnpm add openai --filter @workspace/api-server`

8. Note the deployed backend URL (e.g. `https://coldcraft-api.up.railway.app`).

---

## Step 2 — Deploy the frontend to Vercel

1. Go to [vercel.com](https://vercel.com) → New Project → Import this zip (or your Git repo).
2. Set the **Root Directory** to `artifacts/cold-email-gen`.
3. Set the **Framework Preset** to `Vite`.
4. Set the **Build Command** to:
   ```
   cd ../.. && pnpm install && pnpm run typecheck:libs && cd artifacts/cold-email-gen && PORT=3000 BASE_PATH=/ pnpm run build
   ```
5. Set the **Output Directory** to `dist/public`.
6. Add these environment variables in Vercel:
   - `VITE_CLERK_PUBLISHABLE_KEY=<your Clerk publishable key>`

7. Add a `vercel.json` file inside `artifacts/cold-email-gen/` (create it if it doesn't exist):

```json
{
  "rewrites": [
    { "source": "/api/:path*", "destination": "https://YOUR-BACKEND-URL.up.railway.app/api/:path*" },
    { "source": "/:path*", "destination": "/index.html" }
  ]
}
```

Replace `YOUR-BACKEND-URL` with your actual Railway/Render backend URL.

8. Click Deploy.

---

## Step 3 — Configure Clerk

1. In your Clerk dashboard, go to **Domains** and add your Vercel frontend URL.
2. Add your Railway backend URL as an allowed origin.
3. Make sure the Clerk publishable key matches what you set in both Vercel and Railway.

---

## Environment variables summary

| Variable | Where | Value |
|---|---|---|
| `NODE_ENV` | Backend | `production` |
| `PORT` | Backend | `8080` |
| `DATABASE_URL` | Backend | Auto-injected by Railway/Render PostgreSQL |
| `SESSION_SECRET` | Backend | Any random 32-char string |
| `CLERK_SECRET_KEY` | Backend | From Clerk dashboard |
| `CLERK_PUBLISHABLE_KEY` | Backend | From Clerk dashboard |
| `OPENAI_API_KEY` | Backend | From OpenAI platform |
| `VITE_CLERK_PUBLISHABLE_KEY` | Frontend (Vercel) | From Clerk dashboard |

---

## Quick notes

- The `@workspace/integrations-openai-ai-server` package is Replit-specific. Swap it for the standard `openai` npm package before deploying externally (see Step 1 above).
- The database schema is managed by Drizzle. After deploying the backend, run `pnpm --filter @workspace/db run push` once against your production `DATABASE_URL` to create the tables.
- Clerk's proxy route (`/api/__clerk`) is already configured in the Express server — no changes needed there.
