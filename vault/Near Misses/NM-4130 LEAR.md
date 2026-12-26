---
near_miss: "NM-4130"
symbol: "LEAR"
contract: "0x1712360f046239a0Ab33402dd74A97d049f460C1"
detected_at: "2026-12-24T01:46:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/71=1.10 (need >=2)"
margin_diff: -0.901
margin_diff_pct: -45.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.039
max_drawdown_pct: 0.0
chg_30m_pct: 23.039
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.603
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4130 LEAR

Coin: [[LEAR-171260c1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/71=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +253% (need +50..+300), 1h +253% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $43,698 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/71=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.039%, max drawdown 0.0%, 30m change 23.039%, first touch TP, hypothetical exit TP 20.603% → WIN
