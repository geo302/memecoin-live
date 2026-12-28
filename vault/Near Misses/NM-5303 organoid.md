---
near_miss: "NM-5303"
symbol: "organoid"
contract: "0xA579ae5247d42db083BE95aaD227B96B2E27FdE0"
detected_at: "2026-12-26T21:22:24-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.49 (need >=0.82)"
margin_diff: -0.331
margin_diff_pct: -40.37
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.559
max_drawdown_pct: 0.0
chg_30m_pct: 16.559
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.251
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5303 organoid

Coin: [[organoid-a579fde0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.49 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.49 (need >=0.82)
- [[Rule F3]] PASS: liq $34,288 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/24=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 16.559%, max drawdown 0.0%, 30m change 16.559%, first touch neither, hypothetical exit TIME_30M 14.251% → WIN
