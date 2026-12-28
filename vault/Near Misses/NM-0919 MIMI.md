---
near_miss: "NM-0919"
symbol: "MIMI"
contract: "0x776Fae6a24b4B83239E4154Bb45CEE4Ec5C91DAA"
detected_at: "2026-12-15T21:22:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/62=1.06 (need >=2)"
margin_diff: -0.935
margin_diff_pct: -46.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.345
max_drawdown_pct: 0.0
chg_30m_pct: 23.345
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.903
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0919 MIMI

Coin: [[MIMI-776f1daa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/62=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $30,544 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/62=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.345%, max drawdown 0.0%, 30m change 23.345%, first touch TP, hypothetical exit TP 20.903% → WIN
