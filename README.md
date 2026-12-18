# BTC Scalp Study Bot (paper trading only)

A study copy of the BTC predictor. No Kalshi. It watches **real BTC trades** (Coinbase tape, like aggr.trade),
paper-trades by itself, pings you with the reasons at every entry, and teaches candle and wick reading.
It never places real orders.

## Run on your computer
1. Install Node.js 22+.  2. `node server.js`  3. Open http://localhost:8080
Test without internet data: `MOCK=1 node server.js` (everything labelled MOCK, excluded from the scorecard).

## Host on Render (free)
Push this folder to GitHub, then Render > New > Blueprint > pick the repo. Open the onrender.com link, then Safari Share > Add to Home Screen.
Free tier sleeps when idle (first load ~1 min). Paper trades are saved in your browser, not on the server.

## What the bot does
- Decides once per closed 1-minute candle. One position at a time, 3-minute cooldown.
- **Trend ride**: needs 5/5 (or 4/5 in Settings): 1m+5m trend, price vs VWAP, real buy/sell flow, candle/wick, RSI.
- **Chop scalp**: choppy market + wide-enough range + price at range edge + rejection wick + flow not against it. Target = middle of range.
- Exits: stop, target, 20-minute time stop, or 8 minutes of sideways price.
- Every entry shows a popup (plus sound/vibration/notification) listing each reason with live numbers. Trades tab has a review of every exit.
- Pings only work while the page is open.
