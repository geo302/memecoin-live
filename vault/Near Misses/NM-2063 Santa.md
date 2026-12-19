---
near_miss: "NM-2063"
symbol: "Santa"
contract: "0x44bb05FF207d4d79c519f7384fd26C2f49Df509A"
detected_at: "2026-12-19T00:50:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/75=1.23 (need >=2)"
margin_diff: -0.773
margin_diff_pct: -38.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.678
max_drawdown_pct: -1.018
chg_30m_pct: 0.678
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.315
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2063 Santa

Coin: [[Santa-44bb509a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/75=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.16 (need >=0.82)
- [[Rule F3]] PASS: liq $40,903 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/75=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.678%, max drawdown -1.018%, 30m change 0.678%, first touch neither, hypothetical exit F6_TIME -1.315% → LOSS
