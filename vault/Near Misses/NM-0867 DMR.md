---
near_miss: "NM-0867"
symbol: "DMR"
contract: "0x2b30547a165489d7C6528BF1801f4b4dc33BB175"
detected_at: "2026-12-15T17:10:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/61=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.048
max_drawdown_pct: 0.0
chg_30m_pct: 18.048
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.71
hypothetical_outcome: "WIN"
smart_wallet_count: 9
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0867 DMR

Coin: [[DMR-2b30b175]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/61=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $32,025 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/61=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 18.048%, max drawdown 0.0%, 30m change 18.048%, first touch neither, hypothetical exit TIME_30M 15.71% → WIN
