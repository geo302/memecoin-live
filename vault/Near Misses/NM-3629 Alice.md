---
near_miss: "NM-3629"
symbol: "Alice"
contract: "0xf5dDd95752394B338916D4203cC84F03d94B1764"
detected_at: "2026-12-22T18:39:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/65=1.03 (need >=2)"
margin_diff: -0.969
margin_diff_pct: -48.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.401
max_drawdown_pct: 0.0
chg_30m_pct: 25.401
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.918
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3629 Alice

Coin: [[Alice-f5dd1764]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/65=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $35,734 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/65=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.401%, max drawdown 0.0%, 30m change 25.401%, first touch TP, hypothetical exit TP 22.918% → WIN
