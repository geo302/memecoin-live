---
near_miss: "NM-4388"
symbol: "FSD"
contract: "0x06Adc697E3FC66013cFc6271965B7fDfAAB81A94"
detected_at: "2026-12-24T16:22:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/52=1.31 (need >=2)"
margin_diff: -0.692
margin_diff_pct: -34.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.142
max_drawdown_pct: 0.0
chg_30m_pct: 27.142
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.624
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4388 FSD

Coin: [[FSD-06ad1a94]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/52=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $41,761 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/52=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.142%, max drawdown 0.0%, 30m change 27.142%, first touch TP, hypothetical exit TP 24.624% → WIN
