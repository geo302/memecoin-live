---
near_miss: "NM-4830"
symbol: "PEPE++"
contract: "0xCCd07dC8Db264621aA06292700096C99311b36B9"
detected_at: "2026-12-25T19:39:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/51=1.35 (need >=2)"
margin_diff: -0.647
margin_diff_pct: -32.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.862
max_drawdown_pct: -1.805
chg_30m_pct: 20.756
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.787
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4830 PEPE

Coin: [[PEPE-ccd036b9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/51=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $41,158 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/51=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 27.862%, max drawdown -1.805%, 30m change 20.756%, first touch TP, hypothetical exit TP 22.787% → WIN
