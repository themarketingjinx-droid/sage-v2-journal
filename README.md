# SAGE V2 — Trade Journal

A professional forex trade journal built for serious traders. Track your trades, monitor your P&L, analyse your performance, and manage your risk — all in one clean interface.

Live at: **[your-link-here.vercel.app](https://sage-v2-journal.vercel.app/)**

---

## Features

- **Multi-profile system** — multiple traders can use the same link with completely isolated data
- **Optional PIN protection** — lock your profile so others can't access it
- **Full trade log** — pair, direction, lots, entry, SL, TP, P&L, status
- **Edit trades** — update P&L and close trades after they hit TP/SL
- **Dashboard** — live capital tracker, win rate, best/worst trade, avg R:R, monthly target progress
- **Analytics** — daily P&L chart, pair breakdown, BUY/SELL split, strategy tags, profit factor
- **Trade tagging** — tag trades (Breakout, Trend, OB, FVG, Liquidity etc.)
- **Emotion tracking** — log how you felt on each trade
- **MT5 Sync ready** — connect a Python bridge for near real-time trade import
- **CSV / HTML import** — import MT5 detailed reports directly
- **Mobile friendly** — works on phone with bottom navigation

---

## How to Use

### First Time
1. Open the link
2. If no profiles exist → setup wizard launches automatically
3. Enter your name, avatar, capital, targets and optional PIN
4. Start logging trades

### Returning User
1. Open the link
2. Select your profile from the list
3. Enter PIN if you set one

### Sharing With Others
- Just send them the link
- They click **+ Create New Profile** on the landing screen
- Their data is 100% separate from yours — stored locally in their own browser

---

## MT5 Python Bridge (Optional)

For near real-time trade sync from MetaTrader 5:

**Requirements:**
- Windows PC with MT5 installed and logged in
- Python 3.8+

**Setup:**
```bash
pip install MetaTrader5 flask flask-cors
python sage_bridge.py
```

Then in the app go to **MT5 Sync** tab → enter `http://localhost:5000` → Connect.

For mobile access on the same WiFi, use your PC's local IP instead of localhost:
```
http://192.168.1.XXX:5000
```

---

## Data & Privacy

- All data is stored **locally in your browser** (localStorage)
- Nothing is sent to any server
- Clearing your browser data will erase your journal — export regularly
- Each user's data is stored under a unique ID so profiles never mix

---

## Tech Stack

- Pure HTML / CSS / JavaScript — zero dependencies, zero frameworks
- No backend required
- Deployed as a static site on Vercel

---

## Deploying Your Own Copy

1. Fork or clone this repo
2. Go to [vercel.com](https://vercel.com) → New Project → Import repo
3. Deploy — Vercel auto-detects the `index.html`
4. Share your `.vercel.app` link

---

Built with SAGE V2 · Forex Risk Calculator & Journal System
