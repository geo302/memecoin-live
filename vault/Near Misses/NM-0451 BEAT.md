---
near_miss: "NM-0451"
symbol: "BEAT"
contract: "0xb200000000000000000000533830274cB35aE087"
detected_at: "2026-12-12T01:42:31-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.69 (need >=0.82)"
margin_diff: -0.125
margin_diff_pct: -15.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 69.383
max_drawdown_pct: -4.716
chg_30m_pct: 62.652
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.375
hypothetical_outcome: "WIN"
smart_wallet_count: 8
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0451 BEAT

Coin: [[BEAT-b200e087]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.69 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +300% (need +50..+300), 1h +300% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.69 (need >=0.82)
- [[Rule F3]] PASS: liq $43,883 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/16=3.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 69.383%, max drawdown -4.716%, 30m change 62.652%, first touch TP, hypothetical exit TP 23.375% → WIN
