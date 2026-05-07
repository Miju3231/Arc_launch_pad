# Arc-hub — Memecoin Launchpad on Arc Network

A memecoin terminal for Arc Network testnet. Launch tokens, trade with bonding curves, fully on-chain.

## Stack

- **React 18** + **TypeScript** + **Vite** (standard SPA)
- **React Router v6** for client-side routing
- **TanStack Query** for data fetching
- **Tailwind CSS v3** + **shadcn/ui** components
- **ethers.js v6** for Web3 interaction
- **Supabase** for database
- **lightweight-charts v5** for trading charts

## Deploy to Vercel

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/YOUR_USERNAME/arc-hub.git
git push -u origin main
```

### 2. Import to Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your GitHub repo
3. Framework: **Vite** (auto-detected)
4. Build command: `npm run build`
5. Output directory: `dist`

### 3. Set Environment Variables in Vercel

In **Settings → Environment Variables**, add:

| Key | Value |
|-----|-------|
| `VITE_SUPABASE_URL` | `https://icfegtgudxxzbgcbuwhf.supabase.co` |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | `eyJhbGci...` (your anon key) |

### 4. Deploy!

Vercel will auto-deploy. The `vercel.json` handles SPA routing (all routes → `index.html`).

## Local Development

```bash
npm install
cp .env.example .env   # fill in your Supabase keys
npm run dev
```

## Routes

| Path | Page |
|------|------|
| `/` | Landing |
| `/terminal` | Explore / Token feed |
| `/create` | Create Token |
| `/token/:address` | Token Detail + Trading |
| `/profile` | Wallet Profile |

## Key Changes from Original

The original project used **TanStack Start** (SSR/Cloudflare Workers) with a proprietary `@lovable.dev/vite-tanstack-config` — not deployable to Vercel. This rebuild:

- Replaces TanStack Start → standard **Vite SPA**
- Replaces TanStack Router (file-based SSR) → **React Router v6**
- Removes Cloudflare/SSR server code
- Fixes all router-specific link syntax (`params={{}}` → template literals)
- Converts Tailwind v4 (`oklch`) → Tailwind v3 (HSL custom properties)
- Adds `vercel.json` for SPA routing support
# Arc_launch_pad
