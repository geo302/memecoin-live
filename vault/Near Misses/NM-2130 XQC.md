---
near_miss: "NM-2130"
symbol: "XQC"
contract: "0x7D9367C8DC6BDd10e96DAd61FA1d85Ec3eE8459d"
detected_at: "2026-12-19T04:02:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 109/66=1.65 (need >=2)"
margin_diff: -0.348
margin_diff_pct: -17.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.421
max_drawdown_pct: 0.0
chg_30m_pct: 44.421
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.79
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2130 XQC

Coin: [[XQC-7d93459d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 109/66=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +745% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.67 (need >=0.82)
- [[Rule F3]] PASS: liq $29,642 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 109/66=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.421%, max drawdown 0.0%, 30m change 44.421%, first touch TP, hypothetical exit TP 40.79% → WIN
