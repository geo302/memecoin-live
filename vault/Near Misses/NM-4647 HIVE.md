---
near_miss: "NM-4647"
symbol: "HIVE"
contract: "0xC9230b5BE502E48BceDDCb88182cc995D892d7B9"
detected_at: "2026-12-25T07:30:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/63=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.75
max_drawdown_pct: -0.438
chg_30m_pct: 20.75
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.359
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4647 HIVE

Coin: [[HIVE-c923d7b9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/63=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $39,400 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/63=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 20.75%, max drawdown -0.438%, 30m change 20.75%, first touch neither, hypothetical exit TIME_30M 18.359% → WIN
