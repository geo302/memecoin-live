---
near_miss: "NM-4825"
symbol: "PEPE++"
contract: "0x9f791A2084404db67B2A6FDf877e13aD09c06362"
detected_at: "2026-12-25T19:23:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/51=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.569
max_drawdown_pct: -1.235
chg_30m_pct: 27.569
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.043
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4825 PEPE

Coin: [[PEPE-9f796362]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/51=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +240% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $43,906 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/51=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 27.569%, max drawdown -1.235%, 30m change 27.569%, first touch TP, hypothetical exit TP 25.043% → WIN
