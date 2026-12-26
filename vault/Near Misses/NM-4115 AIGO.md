---
near_miss: "NM-4115"
symbol: "AIGO"
contract: "0xB2000000000000000000003F5E002f7FAd5e324e"
detected_at: "2026-12-24T00:55:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 51/30=1.70 (need >=2)"
margin_diff: -0.3
margin_diff_pct: -15.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 417.706
max_drawdown_pct: -1.254
chg_30m_pct: 417.706
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 55.093
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4115 AIGO

Coin: [[AIGO-b200324e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 51/30=1.70 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +106% (need +50..+300), 1h +106% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $29,151 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 51/30=1.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 417.706%, max drawdown -1.254%, 30m change 417.706%, first touch TP, hypothetical exit TP 55.093% → WIN
