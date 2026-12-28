---
near_miss: "NM-5276"
symbol: "NEWEDEN"
contract: "0xb20000000000000000000029855394d9269216FF"
detected_at: "2026-12-26T19:34:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.30 (need >=0.82)"
margin_diff: -0.521
margin_diff_pct: -63.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.853
max_drawdown_pct: 0.0
chg_30m_pct: 47.853
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.114
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5276 NEWEDEN

Coin: [[NEWEDEN-b20016ff]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.30 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.30 (need >=0.82)
- [[Rule F3]] PASS: liq $60,981 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 45/14=3.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 47.853%, max drawdown 0.0%, 30m change 47.853%, first touch TP, hypothetical exit F6_TIME -0.114% → LOSS
