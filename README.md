# youtube-automation

Production-oriented YouTube automation stack with:
- Next.js app router frontend and API routes
- FastAPI video assembly backend
- Python workers for rendering and uploads
- Postgres (Neon) for data, Better Auth for sessions, Vercel Blob for video files

## Create a video end-to-end (CLI)

The fastest path from trending topic to published YouTube video is the content
pipeline CLI — trend discovery → script/shot list → photos → TTS + captions →
human approval → FFmpeg render → rights manifest → publish:

```bash
npm run pipeline -- create --minutes 1 --aspect 9:16
```

See **[CONTENT_PIPELINE.md](CONTENT_PIPELINE.md)** for setup (only
`OPENAI_API_KEY` is required to start) and all commands.

## Standard package manager

This repo is now standardized on **npm**.

```bash
npm install
npm run lint
npm test
npm run dev
```

Do not commit `pnpm-lock.yaml` or use `pnpm install` in this repo.

## Local app setup

1. Copy the template and fill in required secrets.
   ```bash
   cp .env.example .env.local
   ```
2. Install dependencies.
   ```bash
   npm install
   ```
3. Apply the schema to `DATABASE_URL` (uses `DATABASE_URL_UNPOOLED` when set).
   ```bash
   npm run migrate
   ```
4. Start the Next.js app.
   ```bash
   npm run dev
   ```
4. If you want local video assembly, also start the backend stack.
   ```bash
   docker compose up --build api redis postgres
   ```

## Required environment variables

Minimum app-only flow:
- `DATABASE_URL` (pooled Neon URL is fine at runtime)
- `BETTER_AUTH_SECRET`
- `BETTER_AUTH_URL`
- `BLOB_READ_WRITE_TOKEN` (video file uploads)
- `OPENAI_API_KEY` (optional: script generation falls back to local copy when unset)

Required for YouTube OAuth/upload:
- `YOUTUBE_CLIENT_ID`
- `YOUTUBE_CLIENT_SECRET`
- `NEXTAUTH_URL`

Required for image/video generation routes:
- `FAL_KEY`

Required for scheduled upload cron route:
- `CRON_SECRET`
- `YOUTUBE_ACCESS_TOKEN`

Optional but supported:
- `FASTAPI_URL` or `VIDEO_ASSEMBLY_URL`
- `ELEVENLABS_API_KEY`
- `X_BEARER_TOKEN`
- `X_CONSUMER_KEY`, `X_CONSUMER_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET`
- branding and background music variables from `.env.example`

See `ENV_SETUP.md` for the full matrix and `DEPLOYMENT.md` for the deployment
overview. Vercel and worker setup are intentionally separated in
`docs/VERCEL_DEPLOYMENT.md` and `docs/WORKER_DEPLOYMENT.md`.

## Verification

```bash
npm run lint
npm test
npm run build
```


## Subscriber growth

See [docs/subscriber-growth-playbook.md](docs/subscriber-growth-playbook.md) for tips on turning Shorts and TikTok viewers into subscribers, the myths and don'ts list, and a pre-publish checklist. The short-form content prompt in `lib/content/generation.ts` follows it: one soft "what's next" line after the payoff, no subscribe ask at the start, a series or progress number, and 3-5 topic hashtags.
