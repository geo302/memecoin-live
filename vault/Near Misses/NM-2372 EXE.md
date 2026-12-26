---
near_miss: "NM-2372"
symbol: "EXE"
contract: "0xD6486dd43E1fAb6fEee1757C3354ef3F2D5D789A"
detected_at: "2026-12-19T15:42:30-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.31 (need >=0.82)"
margin_diff: -0.51
margin_diff_pct: -62.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.131
max_drawdown_pct: -5.441
chg_30m_pct: 12.766
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.313
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2372 EXE

Coin: [[EXE-d648789a]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.31 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +120% (need +50..+300), 1h +425% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.31 (need >=0.82)
- [[Rule F3]] PASS: liq $50,450 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 537/7=76.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.131%, max drawdown -5.441%, 30m change 12.766%, first touch neither, hypothetical exit F6_TIME -7.313% → LOSS
