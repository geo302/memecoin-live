---
near_miss: "NM-2078"
symbol: "Santa"
contract: "0xD70685d773997B36E7cAD4c780a797216125B6F0"
detected_at: "2026-12-19T01:23:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 111/67=1.66 (need >=2)"
margin_diff: -0.343
margin_diff_pct: -17.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.562
chg_30m_pct: -2.562
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.492
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2078 Santa

Coin: [[Santa-d706b6f0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 111/67=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +260% (need +50..+300), 1h +657% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.39 (need >=0.82)
- [[Rule F3]] PASS: liq $27,961 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 111/67=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.562%, 30m change -2.562%, first touch neither, hypothetical exit F6_TIME -4.492% → LOSS
