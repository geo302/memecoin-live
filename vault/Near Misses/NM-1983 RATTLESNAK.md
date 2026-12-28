---
near_miss: "NM-1983"
symbol: "RATTLESNAK"
contract: "0x71dea49159A2C64CE046273B704C0fe57380C2b7"
detected_at: "2026-12-18T20:56:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/58=1.57 (need >=2)"
margin_diff: -0.431
margin_diff_pct: -21.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.721
chg_30m_pct: -8.721
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.529
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1983 RATTLESNAK

Coin: [[RATTLESNAK-71dec2b7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/58=1.57 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +616% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.58 (need >=0.82)
- [[Rule F3]] PASS: liq $27,182 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/58=1.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.721%, 30m change -8.721%, first touch neither, hypothetical exit F6_TIME -10.529% → LOSS
