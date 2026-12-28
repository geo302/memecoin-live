---
near_miss: "NM-4786"
symbol: "TAPP"
contract: "0x967d060a11C1D0D8293881CD7014b84804D58adC"
detected_at: "2026-12-25T17:11:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/64=1.30 (need >=2)"
margin_diff: -0.703
margin_diff_pct: -35.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.881
max_drawdown_pct: 0.0
chg_30m_pct: 20.881
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.488
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4786 TAPP

Coin: [[TAPP-967d8adc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/64=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $43,864 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/64=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 20.881%, max drawdown 0.0%, 30m change 20.881%, first touch neither, hypothetical exit TIME_30M 18.488% → WIN
