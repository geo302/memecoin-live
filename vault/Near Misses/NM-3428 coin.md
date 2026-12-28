---
near_miss: "NM-3428"
symbol: "솔라나"
contract: "0x3F038a4230b3eaE90AF786338Ce08eb5DD4D123b"
detected_at: "2026-12-22T05:40:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/59=1.27 (need >=2)"
margin_diff: -0.729
margin_diff_pct: -36.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.486
max_drawdown_pct: 0.0
chg_30m_pct: 29.486
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.922
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3428 coin

Coin: [[coin-3f03123b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/59=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,552 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/59=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.486%, max drawdown 0.0%, 30m change 29.486%, first touch TP, hypothetical exit TP 26.922% → WIN
