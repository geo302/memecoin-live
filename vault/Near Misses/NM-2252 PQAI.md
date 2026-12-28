---
near_miss: "NM-2252"
symbol: "PQAI"
contract: "0xB2000000000000000000003eD0bAe43C87095Ff0"
detected_at: "2026-12-19T09:28:43-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.31 (need >=0.82)"
margin_diff: -0.511
margin_diff_pct: -62.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 210.795
max_drawdown_pct: 0.0
chg_30m_pct: 155.417
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.646
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2252 PQAI

Coin: [[PQAI-b2005ff0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.31 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.31 (need >=0.82)
- [[Rule F3]] PASS: liq $40,265 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/4=6.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 210.795%, max drawdown 0.0%, 30m change 155.417%, first touch TP, hypothetical exit TP 23.646% → WIN
