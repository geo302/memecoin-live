---
near_miss: "NM-4114"
symbol: "LEAR"
contract: "0x9644be6dC2516ea545B0967d30ec11E156eCfC93"
detected_at: "2026-12-24T00:53:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/49=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.604
max_drawdown_pct: 0.0
chg_30m_pct: 52.604
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.143
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4114 LEAR

Coin: [[LEAR-9644fc93]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/49=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $37,777 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/49=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 52.604%, max drawdown 0.0%, 30m change 52.604%, first touch TP, hypothetical exit TP 19.143% → WIN
