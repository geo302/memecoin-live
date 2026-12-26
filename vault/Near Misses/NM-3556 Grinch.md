---
near_miss: "NM-3556"
symbol: "Grinch"
contract: "0xC7cF180c9F529e99d8985Bf5E5093eB77F97060A"
detected_at: "2026-12-22T14:03:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/67=1.21 (need >=2)"
margin_diff: -0.791
margin_diff_pct: -39.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.352
max_drawdown_pct: 0.0
chg_30m_pct: 2.352
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.326
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3556 Grinch

Coin: [[Grinch-c7cf060a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/67=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +260% (need +50..+300), 1h +260% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $42,080 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/67=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.352%, max drawdown 0.0%, 30m change 2.352%, first touch neither, hypothetical exit F6_TIME 0.326% → WIN
