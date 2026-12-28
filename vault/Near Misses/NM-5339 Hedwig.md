---
near_miss: "NM-5339"
symbol: "Hedwig"
contract: "0xAA93A8C7461C8784F875F0C36Bf3107DA964fE85"
detected_at: "2026-12-26T23:28:45-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.39 (need >=0.82)"
margin_diff: -0.43
margin_diff_pct: -52.44
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 88.786
max_drawdown_pct: 0.0
chg_30m_pct: 58.909
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.974
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5339 Hedwig

Coin: [[Hedwig-aa93fe85]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.39 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +120% (need +50..+300), 1h +120% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.39 (need >=0.82)
- [[Rule F3]] PASS: liq $35,174 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 42/16=2.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 88.786%, max drawdown 0.0%, 30m change 58.909%, first touch TP, hypothetical exit TP 38.974% → WIN
