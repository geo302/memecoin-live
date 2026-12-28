---
near_miss: "NM-0065"
symbol: "SVAG"
contract: "0x0682aF70aF8387F79A016907048AD40b30216e8e"
detected_at: "2026-11-28T22:03:08-05:00"
failed_check: "F1"
failed_detail: "5m +615% (need +50..+150)"
margin_diff: 465.0
margin_diff_pct: 310.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 110.258
max_drawdown_pct: 0.0
chg_30m_pct: 71.026
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.756
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0065 SVAG

Coin: [[SVAG-06826e8e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +615% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +615% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,841 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/20=3.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 110.258%, max drawdown 0.0%, 30m change 71.026%, first touch TP, hypothetical exit TP 38.756% → WIN
