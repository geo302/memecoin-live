---
near_miss: "NM-1236"
symbol: "POICHONK"
contract: "0xC5B9055CFbD58C5d723EdA85BEE67c9111B674Fa"
detected_at: "2026-12-16T22:40:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/58=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.809
max_drawdown_pct: 0.0
chg_30m_pct: 25.809
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.318
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1236 POICHONK

Coin: [[POICHONK-c5b974fa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/58=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $33,801 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/58=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.809%, max drawdown 0.0%, 30m change 25.809%, first touch TP, hypothetical exit TP 23.318% → WIN
