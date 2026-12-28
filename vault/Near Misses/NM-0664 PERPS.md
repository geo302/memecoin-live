---
near_miss: "NM-0664"
symbol: "PERPS"
contract: "0xb464795134c02302b15A0F1DECD36D91b53d8678"
detected_at: "2026-12-13T22:05:17-05:00"
failed_check: "F1"
failed_detail: "5m +512% (need +50..+300), 1h +512% (need <= +3500)"
margin_diff: 212.0
margin_diff_pct: 70.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.261
max_drawdown_pct: -4.026
chg_30m_pct: 13.261
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.018
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0664 PERPS

Coin: [[PERPS-b4648678]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +512% (need +50..+300), 1h +512% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +512% (need +50..+300), 1h +512% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $23,833 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/27=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.261%, max drawdown -4.026%, 30m change 13.261%, first touch neither, hypothetical exit TIME_30M 11.018% → WIN
