---
near_miss: "NM-4947"
symbol: "FMM"
contract: "0x504cF41DaAb9D0466F68db19D3d99501d069fCaf"
detected_at: "2026-12-26T01:14:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/69=1.26 (need >=2)"
margin_diff: -0.739
margin_diff_pct: -36.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.461
max_drawdown_pct: -5.204
chg_30m_pct: 4.461
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.392
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4947 FMM

Coin: [[FMM-504cfcaf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/69=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +267% (need +50..+300), 1h +267% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $44,971 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/69=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 4.461%, max drawdown -5.204%, 30m change 4.461%, first touch neither, hypothetical exit F6_TIME 2.392% → WIN
