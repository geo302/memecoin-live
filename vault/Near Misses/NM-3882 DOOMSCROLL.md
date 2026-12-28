---
near_miss: "NM-3882"
symbol: "DOOMSCROLL"
contract: "0x2Fab7535E08AA4c6998f12698825454caA272F8f"
detected_at: "2026-12-23T10:23:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/53=1.26 (need >=2)"
margin_diff: -0.736
margin_diff_pct: -36.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.213
max_drawdown_pct: -4.155
chg_30m_pct: 2.213
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.189
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3882 DOOMSCROLL

Coin: [[DOOMSCROLL-2fab2f8f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/53=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,747 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/53=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.213%, max drawdown -4.155%, 30m change 2.213%, first touch neither, hypothetical exit F6_TIME 0.189% → WIN
