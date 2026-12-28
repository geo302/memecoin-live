---
near_miss: "NM-1921"
symbol: "jesus"
contract: "0xcbEe92d38eEbBB155b59e10D516b7625Dff55dE6"
detected_at: "2026-12-18T17:30:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/65=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.494
max_drawdown_pct: 0.0
chg_30m_pct: 22.494
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.068
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1921 jesus

Coin: [[jesus-cbee5de6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/65=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,663 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/65=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.494%, max drawdown 0.0%, 30m change 22.494%, first touch TP, hypothetical exit TP 20.068% → WIN
