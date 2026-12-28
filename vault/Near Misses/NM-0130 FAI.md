---
near_miss: "NM-0130"
symbol: "FAI"
contract: "0x8d378a3Ed616b170765349F7780323fe342D3EEd"
detected_at: "2026-12-04T08:34:04-05:00"
failed_check: "F1"
failed_detail: "5m +893% (need +50..+150)"
margin_diff: 743.0
margin_diff_pct: 495.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.423
max_drawdown_pct: -23.322
chg_30m_pct: -23.322
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.149
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0130 FAI

Coin: [[FAI-8d373eed]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +893% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +893% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $39,743 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 110/43=2.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 67.423%, max drawdown -23.322%, 30m change -23.322%, first touch TP, hypothetical exit TP 21.149% → WIN
