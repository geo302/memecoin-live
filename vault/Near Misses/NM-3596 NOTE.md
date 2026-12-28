---
near_miss: "NM-3596"
symbol: "NOTE"
contract: "0xCdd097e1Dd79840BA5Cd5cb6FE6bc000DC4C7E37"
detected_at: "2026-12-22T16:46:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/50=1.28 (need >=2)"
margin_diff: -0.72
margin_diff_pct: -36.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.306
max_drawdown_pct: 0.0
chg_30m_pct: 48.306
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.048
hypothetical_outcome: "WIN"
smart_wallet_count: 12
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3596 NOTE

Coin: [[NOTE-cdd07e37]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/50=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,861 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/50=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.306%, max drawdown 0.0%, 30m change 48.306%, first touch TP, hypothetical exit TP 22.048% → WIN
