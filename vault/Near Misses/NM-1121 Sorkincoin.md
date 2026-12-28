---
near_miss: "NM-1121"
symbol: "Sorkincoin"
contract: "0xDAa4587DfBAcC6B89C5e5917b88436AA158B12AD"
detected_at: "2026-12-16T13:50:45-05:00"
failed_check: "F1"
failed_detail: "5m +626% (need +50..+300), 1h +626% (need <= +3500)"
margin_diff: 326.0
margin_diff_pct: 108.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 75.465
max_drawdown_pct: 0.0
chg_30m_pct: 26.251
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 71.991
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-1121 Sorkincoin

Coin: [[Sorkincoin-daa412ad]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +626% (need +50..+300), 1h +626% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +626% (need +50..+300), 1h +626% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $30,791 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 148/12=12.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 20.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 75.465%, max drawdown 0.0%, 30m change 26.251%, first touch TP, hypothetical exit TP 71.991% → WIN
