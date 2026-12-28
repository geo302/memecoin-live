---
near_miss: "NM-2283"
symbol: "OHARA"
contract: "0x7dF24648135a6f1F2C70a913311afc245FE7d1ad"
detected_at: "2026-12-19T10:47:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/55=1.29 (need >=2)"
margin_diff: -0.709
margin_diff_pct: -35.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.634
max_drawdown_pct: 0.0
chg_30m_pct: 22.634
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.205
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2283 OHARA

Coin: [[OHARA-7df2d1ad]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/55=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,040 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/55=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.634%, max drawdown 0.0%, 30m change 22.634%, first touch TP, hypothetical exit TP 20.205% → WIN
