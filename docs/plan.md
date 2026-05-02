# Plan: Golf Trading Control Room (mobile-friendly React/Vite SPA)

> Status: **proposed** — awaiting audit before any implementation work begins.

## Context
The repo `golf-trader` is empty — just a README on branch `claude/golf-trading-dashboard-lsMea`. We need to bootstrap a Vite + React single-page app that polls three Kalshi public event endpoints every 30 seconds, displays a $50 manual trading control room (no order execution), calculates derived market metrics, and produces action labels for tracked positions plus surfaces watchlist movers, related-market lag signals, and liquidity warnings. The UI must be readable on an iPhone.

Kalshi's public endpoints often allow CORS, but to be safe in both dev and prod the app will route requests through `/api/kalshi/*` and ship a Vite dev proxy plus a small Express server for production (and as the CORS fallback the user mentioned). No secrets, no auth, no order placement.

## Stack
- Vite + React 18 (plain JavaScript / JSX — keeps it light and easy to iterate)
- Plain CSS (mobile-first, single-column cards, sticky header) — no UI library
- Express (only for the production proxy + static-asset server)

## File layout
```
golf-trader/
├── package.json
├── vite.config.js              # dev proxy /api/kalshi -> api.elections.kalshi.com
├── index.html
├── server.js                   # prod: serve dist/ + proxy /api/kalshi
├── src/
│   ├── main.jsx
│   ├── App.jsx                 # shell: header + sections
│   ├── styles.css              # mobile-first cards, action color tokens
│   ├── config/
│   │   ├── positions.js        # 3 tracked positions (ticker, shares, entry, cost, target, stop)
│   │   └── watchlist.js        # Top10 / Top5 / Winner ticker arrays
│   ├── hooks/
│   │   └── useKalshiData.js    # fetch all 3 events every 30s, expose markets-by-ticker map
│   ├── utils/
│   │   ├── market.js           # deriveMetrics(market), spreadLabel, positionAction, fmt helpers
│   │   └── lag.js              # groupByPlayer + lag rule evaluation
│   └── components/
│       ├── Header.jsx          # sticky: total value, cash, P/L, last-refresh timestamp
│       ├── PortfolioCard.jsx
│       ├── PositionCard.jsx    # one card per tracked position w/ big action label
│       ├── WatchlistSection.jsx
│       ├── MoversSection.jsx
│       ├── LagSection.jsx
│       └── WarningsSection.jsx
```

## Data flow
1. `useKalshiData` runs an initial fetch then `setInterval(30_000)`. It hits:
   - `/api/kalshi/trade-api/v2/events/KXPGATOP10-CAC26?with_nested_markets=true`
   - `/api/kalshi/trade-api/v2/events/KXPGATOP5-CAC26?with_nested_markets=true`
   - `/api/kalshi/trade-api/v2/events/KXPGATOUR-CAC26?with_nested_markets=true`
   via `Promise.all`. It flattens `event.markets[]` from each response into a single `Map<ticker, market>` plus a `lastRefresh` timestamp and `error` state.
2. `deriveMetrics(market)` in `utils/market.js` converts Kalshi's cent-scale fields to dollars and returns `{ yesBid, yesAsk, noBid, noAsk, spread, midpoint, lastPrice, previousPrice, move, volume24h, openInterest }`. Kalshi fields used: `yes_bid`, `yes_ask`, `no_bid`, `no_ask`, `last_price`, `previous_price`, `volume_24h`, `open_interest` (each divided by 100 except volume/OI).
3. Components consume the ticker map and the position/watchlist config to render sections.

## Logic details

### Action label (tracked positions) — `utils/market.js`
Order matters; first match wins:
```
if (yesBid >= target)                  -> "SELL HALF"      (green)
else if (yesBid > 0 && yesBid <= stop) -> "EXIT / SALVAGE" (red)
else if (yesBid === 0)                 -> "HOLD / NO BID"  (amber)
else                                   -> "HOLD"           (gray)
```

### Spread label
```
spread <= 0.03 -> TIGHT    (green)
spread <= 0.07 -> CAUTION  (amber)
spread  > 0.07 -> WIDE     (red)
```

### Biggest movers
Take all watchlist tickers, sort by `Math.abs(move)` desc, render the top 8.

### No-bid / wide-spread warnings
Filter watchlist markets where `yesBid === 0` OR `spread > 0.07` (label which condition triggered).

### Related-market lag — `utils/lag.js`
Group markets by `subtitle` (player name). For each player with at least two of {Top 10, Top 5, Winner}, evaluate against the Top10/Top5/Winner moves:
- Top10 move ≥ +0.10 AND Top5 move < +0.04  → "Top 5 lagging Top 10"
- Top5 move ≥ +0.08 AND Winner move < +0.02 → "Winner lagging Top 5"
- Winner move ≥ +0.02 AND Top5 move < +0.04 → "Top 5 lagging Winner"

### Portfolio totals — `PortfolioCard`
- `marketValue = sum(position.shares * yesBid)` using current bid for each tracked position
- `cost = sum(position.cost)` (= 26.86)
- `pl = marketValue - cost`
- `total = cash (23.14) + marketValue`

## Tracked positions (`config/positions.js`)
```
[
  { ticker:"KXPGATOP10-CAC26-BCAU", player:"Bud Cauley",       market:"Top 10 YES", shares:48, entry:0.25, cost:12.00, target:0.38, stop:0.15 },
  { ticker:"KXPGATOP10-CAC26-TPEN", player:"Taylor Pendrith",  market:"Top 10 YES", shares:25, entry:0.40, cost:10.00, target:0.52, stop:0.30 },
  { ticker:"KXPGATOP5-CAC26-TPEN",  player:"Taylor Pendrith",  market:"Top 5 YES",  shares:27, entry:0.18, cost: 4.86, target:0.35, stop:0.10 },
]
```
Cash: `23.14` exported as a const.

## Watchlist (`config/watchlist.js`)
Three arrays exactly as supplied (Top10 has 11 tickers, Top5 has 4, Winner has 5).

**Top 10**
```
KXPGATOP10-CAC26-BCAU
KXPGATOP10-CAC26-TPEN
KXPGATOP10-CAC26-WKIM
KXPGATOP10-CAC26-NTAY
KXPGATOP10-CAC26-RFOW
KXPGATOP10-CAC26-JSPI
KXPGATOP10-CAC26-ALS
KXPGATOP10-CAC26-KKIT
KXPGATOP10-CAC26-TFLE
KXPGATOP10-CAC26-GWOO
KXPGATOP10-CAC26-CAME
```

**Top 5**
```
KXPGATOP5-CAC26-TPEN
KXPGATOP5-CAC26-WKIM
KXPGATOP5-CAC26-JSPI
KXPGATOP5-CAC26-CAME
```

**Winner**
```
KXPGATOUR-CAC26-CAME
KXPGATOUR-CAC26-JSPI
KXPGATOUR-CAC26-SSCH
KXPGATOUR-CAC26-TPEN
KXPGATOUR-CAC26-BCAU
```

## Vite dev proxy (`vite.config.js`)
```js
server: {
  proxy: {
    '/api/kalshi': {
      target: 'https://api.elections.kalshi.com',
      changeOrigin: true,
      rewrite: p => p.replace(/^\/api\/kalshi/, ''),
    },
  },
},
```

## Production server (`server.js`)
Tiny Express app — serves `dist/` and proxies `/api/kalshi/*` to `https://api.elections.kalshi.com/*` (using built-in `fetch`). Runs only for production deployment; not required for `npm run dev`.

## Mobile UI guidelines
- Single-column card layout, 16px gutter, max-width 480px centered on larger screens.
- Sticky top summary bar showing total value, cash, P/L, last-refresh "HH:MM:SS" + a "stale" indicator if `Date.now() - lastRefresh > 60s`.
- Action labels rendered as full-width pill badges, font-size ~22px so they're glanceable.
- Color tokens: green `#16a34a`, red `#dc2626`, amber `#d97706`, gray `#475569`, background `#0f172a`, surface `#1e293b`, text `#f1f5f9` (dark mode by default — easy on the eyes during a live session).
- Section headings as `<h2>` with subtle uppercase styling; collapsible via `<details>` for long sections (Watchlist).
- Touch targets ≥ 44px.

## Verification
1. `npm install`
2. `npm run dev` → open `http://localhost:5173` on desktop and via mobile device on the same LAN (or Chrome DevTools mobile emulation set to iPhone 14).
3. Confirm the three requests succeed in the Network panel against `/api/kalshi/...`. Verify the proxy strips the prefix correctly.
4. Wait ≥ 30s and confirm a second poll fires; the refresh timestamp updates.
5. Sanity-check derived values for one market against the raw response (e.g. yesBid/yesAsk math, midpoint, move sign).
6. Verify each tracked position renders with the correct action by temporarily forcing test values via DevTools (e.g. paste a synthetic market into the map) — SELL HALF, EXIT/SALVAGE, HOLD/NO BID, HOLD all produce the right pill colors.
7. Spot-check lag flags by mocking moves that satisfy each rule.
8. `npm run build && node server.js` → load `http://localhost:3000`, confirm the proxy still works when no Vite dev server is running (this is the CORS fallback).
9. Resize to 375×812 (iPhone) and check there's no horizontal scroll; sticky header stays visible while scrolling.

## Out of scope
- No order execution, no Kalshi auth.
- No persistence — `previous_price` from the API drives the move column; we don't store our own history.
- No tests beyond manual verification (small dashboard, fast feedback loop).

## Audit checklist (questions for the reviewing AI)
- Are the action-label thresholds and ordering correct? (Especially the `yesBid > 0 && yesBid <= stop` guard before the `yesBid === 0` branch.)
- Is dividing Kalshi `*_price`/`*_bid`/`*_ask` fields by 100 the right unit conversion for this dataset?
- Does grouping markets by `subtitle` reliably collapse the same player across Top 10 / Top 5 / Winner events, or should we key off ticker suffix instead?
- Do the lag thresholds match the spec exactly (≥ vs >)?
- Is the `/api/kalshi` proxy approach acceptable, or should we hit the Kalshi API directly first and only fall back to a proxy on CORS failure?
- Any concerns about polling 3 endpoints every 30 s from the browser (rate limits, retry/backoff on failure)?
