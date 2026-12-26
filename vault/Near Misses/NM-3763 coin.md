---
near_miss: "NM-3763"
symbol: "⏸️"
contract: "0xBD5a8368dfFDFb3Ae834B8499483C0824Ca686aE"
detected_at: "2026-12-23T02:45:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/51=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.867
max_drawdown_pct: 0.0
chg_30m_pct: 42.867
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.682
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3763 coin

Coin: [[coin-bd5a86ae]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/51=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,160 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/51=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.867%, max drawdown 0.0%, 30m change 42.867%, first touch TP, hypothetical exit TP 20.682% → WIN
