---
near_miss: "NM-3951"
symbol: "Ollie"
contract: "0x006e0fc1fc521C436e8F6A4Bf584c7b3DD9D72d4"
detected_at: "2026-12-23T15:05:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/67=1.13 (need >=2)"
margin_diff: -0.866
margin_diff_pct: -43.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.814
max_drawdown_pct: 0.0
chg_30m_pct: 37.814
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.085
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3951 Ollie

Coin: [[Ollie-006e72d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/67=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $36,659 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/67=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 37.814%, max drawdown 0.0%, 30m change 37.814%, first touch TP, hypothetical exit TP 35.085% → WIN
