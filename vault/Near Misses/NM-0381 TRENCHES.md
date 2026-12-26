---
near_miss: "NM-0381"
symbol: "TRENCHES"
contract: "0xa6634858691e66BAB6f4DB74EB0cfb950a22A3BF"
detected_at: "2026-12-10T06:17:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.203
margin_diff_pct: -24.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.066
max_drawdown_pct: 0.0
chg_30m_pct: 5.066
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.985
hypothetical_outcome: "WIN"
smart_wallet_count: 50
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0381 TRENCHES

Coin: [[TRENCHES-a663a3bf]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $22,459 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/41=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.066%, max drawdown 0.0%, 30m change 5.066%, first touch neither, hypothetical exit F6_TIME 2.985% → WIN
