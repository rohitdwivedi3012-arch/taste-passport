# Taste Passport

Scan the QR code on your restaurant table, answer 3 quick taste questions, and get 5 dish picks from today's menu in under a minute. It works in the phone's browser, with no app to download.

## What's here

- `app/` — the Vite + React + TypeScript prototype (mock data, no real orders or payments)
- `*.dc.html` and `canvas.json` — design references from the Claude design canvas
- `Screen Plan.md` — the product flow and rules, including the allergy rule

## Run it locally

```bash
cd app
npm install
npm run dev
```

Open the URL Vite prints, with `/t/demo/12` added. Go to `/screens` to see every screen.

- `npm test` runs the ranking tests
- `npm run build` checks types and builds for production

The app deploys to Vercel from `app/` (see `vercel.json`).
