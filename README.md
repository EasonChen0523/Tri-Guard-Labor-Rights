# 勞權三線守護 (Tri-Guard Labor Rights)

A labor-rights helper prototype. It turns one worker's description into draft complaint letters for labor insurance, labor inspection, and tax reporting channels.

## Status

Early prototype for local use. It is not legal advice, and model output may be wrong. Do not treat generated text as a finished filing.

## Run locally

Requires Node.js.

1. `npm install`
2. Copy `.env.example` to `.env.local` and set `GEMINI_API_KEY`.
3. `npm run dev` — serves at http://localhost:3000
4. `npm run build` — production bundle in `dist/`

## Known limitation

The API key is bundled into the frontend. `vite.config.ts` reads `GEMINI_API_KEY` and injects it into client code, so anyone who loads the app can extract it. A backend proxy is planned before any real deployment. Do not publish this prototype with a live key.
