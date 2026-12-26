---
near_miss: "NM-3570"
symbol: "GOOSE"
contract: "0xb20000000000000000000095f8979C555920049F"
detected_at: "2026-12-22T15:00:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.74 (need >=0.82)"
margin_diff: -0.08
margin_diff_pct: -9.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 293.736
max_drawdown_pct: -6.637
chg_30m_pct: 293.736
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.772
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3570 GOOSE

Coin: [[GOOSE-b200049f]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.74 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.74 (need >=0.82)
- [[Rule F3]] PASS: liq $23,425 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/23=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 293.736%, max drawdown -6.637%, 30m change 293.736%, first touch TP, hypothetical exit TP 24.772% → WIN
