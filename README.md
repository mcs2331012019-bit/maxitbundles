# MaxIt Starlink to Cell — order page + Telegram backend

This is a small, self-hosted server. It serves the order page and, the
moment a customer submits their number, calls Telegram's Bot API directly
from the server — fully automatic, no tap, no approval.

This only works because the page is now served by **your own backend**
instead of a published Claude artifact. A Claude artifact page is sandboxed
and can never call an outside API like Telegram's directly; that's a
platform limitation, not a bug. Moving everything here removes that limit.

## 1. Create a Telegram bot
1. In Telegram, open a chat with **@BotFather**.
2. Send `/newbot` and follow the prompts. You'll get a **bot token** that
   looks like `123456789:AAExample...`.
3. Open a chat with **your new bot** (search its username) and send it any
   message, e.g. "hi". This step is required — a bot can't message you
   until you've messaged it first.
4. In a browser, visit:
   `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`
   Find `"chat":{"id":123456789, ...}` in the response — that number is
   your **chat ID**.

## 2. Configure
```bash
cp .env.example .env
```
Edit `.env` and fill in:
```
TELEGRAM_BOT_TOKEN=your token from BotFather
TELEGRAM_CHAT_ID=your chat id
```

## 3. Run locally
```bash
npm install
npm start
```
Open `http://localhost:3000` — place a test order and check your Telegram.

## 4. Deploy so customers can reach it

### Option A — Vercel
Vercel doesn't run `server.js` directly (it can't run a long-lived
`app.listen()` process) — it runs the files under `api/` as individual
serverless functions and serves `public/` as static files. This repo
already has both: `api/order.js` is the serverless version of the same
Telegram logic, and `public/index.html` is unchanged.

1. In the Vercel dashboard, **Add New → Project**, import this GitHub repo.
2. **Root Directory**: make sure it's set to the folder that directly
   contains `package.json`, `public/`, and `api/` — not a parent folder
   that merely contains that folder. (This was the cause of the 404: if
   Root Directory points above where these actually live, Vercel finds
   nothing to serve.)
3. **Framework Preset**: "Other" (no build step needed).
4. **Environment Variables**: add `TELEGRAM_BOT_TOKEN` and
   `TELEGRAM_CHAT_ID` under Project Settings → Environment Variables
   (this replaces `.env`, which Vercel never reads).
5. Deploy. The page loads at your `*.vercel.app` URL, and the frontend's
   `fetch("/api/order")` is automatically routed to `api/order.js`.

`server.js` is still there for local development (`npm start`) — Vercel
simply ignores it.

### Option B — a plain Node host
Any of these run `server.js` as-is (long-lived process, no `api/` folder
needed):
- **Render.com** — "New Web Service", connect this folder/repo, build
  command `npm install`, start command `npm start`, add the two env vars
  in its dashboard.
- **Railway.app** — similar one-click deploy, add env vars in Settings.
- **Fly.io** — `fly launch` then `fly secrets set TELEGRAM_BOT_TOKEN=... TELEGRAM_CHAT_ID=...`

Whichever you pick, set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` as
environment variables there (never commit `.env` itself).

## What changed from the Claude artifact version
- `public/index.html` is the same design, but order submission now calls
  `POST /api/order` on this same server instead of Claude's artifact
  storage.
- `server.js` receives that call and forwards it straight to
  `api.telegram.org` with your bot token — no customer action, no delay
  beyond the network round trip.
- The old `#admin` live-dashboard page is no longer needed, since Telegram
  itself is now the live feed. It can be added back later (e.g. logging
  orders to a small database) if you also want a searchable history.
