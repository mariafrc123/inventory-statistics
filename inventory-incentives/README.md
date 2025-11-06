
# Inventory Usage & Incentives (Next.js + Tailwind)

This is a minimal Next.js app that includes your **Statistics** and **Incentives** tabs.
It uses local lightweight UI components (no shadcn install required).

## Run locally
```bash
npm install
npm run dev
```
The app will start at http://localhost:3000

## Deploy (Vercel)
1. Push this folder to a GitHub repository.
2. Go to https://vercel.com → New Project → Import the repo → Deploy.

## Project structure
- `app/page.tsx` – the full UI
- `components/ui/*` – small Tailwind-based UI components
- Tailwind is configured under `tailwind.config.ts` and `app/globals.css`.
