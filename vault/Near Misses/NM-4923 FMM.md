---
near_miss: "NM-4923"
symbol: "FMM"
contract: "0x15CfcBb6a9A1db2f61E19676e33c6e65f2389fac"
detected_at: "2026-12-26T00:03:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/65=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.701
max_drawdown_pct: -7.482
chg_30m_pct: 9.701
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.528
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4923 FMM

Coin: [[FMM-15cf9fac]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/65=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $42,650 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/65=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 9.701%, max drawdown -7.482%, 30m change 9.701%, first touch neither, hypothetical exit F6_TIME 7.528% → WIN
