---
near_miss: "NM-4702"
symbol: "ARRAKEEN"
contract: "0xe7fdB35a41F5a6472444852d47c0Ad5C927156c7"
detected_at: "2026-12-25T11:01:45-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.45 (need >=0.82)"
margin_diff: -0.369
margin_diff_pct: -45.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.217
max_drawdown_pct: 0.0
chg_30m_pct: 43.217
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.381
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4702 ARRAKEEN

Coin: [[ARRAKEEN-e7fd56c7]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.45 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.45 (need >=0.82)
- [[Rule F3]] PASS: liq $37,292 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 38/19=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 43.217%, max drawdown 0.0%, 30m change 43.217%, first touch TP, hypothetical exit TP 40.381% → WIN
