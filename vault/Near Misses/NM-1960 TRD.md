---
near_miss: "NM-1960"
symbol: "TRD"
contract: "0x3c53b3aD6c42edC8d84d41cb32f08c68a753cE63"
detected_at: "2026-12-18T19:40:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/81=1.02 (need >=2)"
margin_diff: -0.975
margin_diff_pct: -48.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.103
max_drawdown_pct: 0.0
chg_30m_pct: 8.675
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 6.523
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1960 TRD

Coin: [[TRD-3c53ce63]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/81=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $36,567 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/81=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 11.103%, max drawdown 0.0%, 30m change 8.675%, first touch neither, hypothetical exit TIME_30M 6.523% → WIN
