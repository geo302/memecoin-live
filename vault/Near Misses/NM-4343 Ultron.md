---
near_miss: "NM-4343"
symbol: "Ultron"
contract: "0xb4B881A587EF990678965b3b1159a5571ec4b7EB"
detected_at: "2026-12-24T13:43:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/58=1.38 (need >=2)"
margin_diff: -0.621
margin_diff_pct: -31.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.803
max_drawdown_pct: -0.91
chg_30m_pct: 22.456
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.173
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4343 Ultron

Coin: [[Ultron-b4b8b7eb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/58=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $40,449 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/58=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.803%, max drawdown -0.91%, 30m change 22.456%, first touch TP, hypothetical exit TP 30.173% → WIN
