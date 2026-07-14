# 🌍 Flag Frenzy — Live Flag Trivia

Kahoot-style flag trivia for up to 60 players. Host controls the pace from one screen; players scan a QR code and play on their phones. One HTML file, no build step.

## How it works

- **Host** opens the site → "Host a game" → gets a QR code + 4-letter code
- **Players** scan the QR (or enter the code), pick a nickname
- Host starts → everyone sees the same flag at the same time → 4 choices, timed
- Points = 500 for correct + up to 500 speed bonus
- Live leaderboard after each question, podium at the end

## Setup (one-time, ~5 minutes)

### 1. Firebase (the realtime backend — free)

1. Go to [console.firebase.google.com](https://console.firebase.google.com) → **Add project** (any name, disable Analytics)
2. In the project: **Build → Realtime Database → Create Database** → pick a location → start in **test mode**
3. Click the **⚙️ gear → Project settings → Your apps → Web app (`</>`)** → register (no hosting needed)
4. Copy the config values shown and paste them into the `FIREBASE_CONFIG` object near the top of the `<script>` in `index.html`. You only need: `apiKey`, `authDomain`, `databaseURL`, `projectId`.
   - `databaseURL` is shown on the Realtime Database page if it's not in the config snippet.

> Test mode rules expire after 30 days. For a party game that's fine — or set rules to:
> ```json
> { "rules": { "games": { ".read": true, ".write": true } } }
> ```
> This is an open database — fine for trivia night, don't store anything sensitive.

### 2. Deploy to Vercel (free)

**Option A — via GitHub (recommended):**
1. Create a new GitHub repo, upload `index.html` (with your Firebase config pasted in)
2. Go to [vercel.com](https://vercel.com) → sign in with GitHub → **Add New → Project** → import the repo
3. No framework, no build settings — just Deploy
4. You get a URL like `flag-trivia.vercel.app`

**Option B — Vercel CLI:**
```bash
npm i -g vercel
cd flag-trivia
vercel --prod
```

### 3. Game night

1. Open your Vercel URL on a laptop/projector → **Host a game**
2. Players scan the QR code on screen → done

## Capacity notes

- Firebase free tier allows **100 simultaneous connections** — comfortably fits 60 players + host
- Flags load from flagcdn.com (free CDN), so your database only moves tiny JSON messages

## Files

- `index.html` — the entire app (host + player views)
