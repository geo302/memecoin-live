---
near_miss: "NM-3425"
symbol: "솔라나"
contract: "0x9F275C934B96B0f3e7441c9CEa72112d99AFAc8c"
detected_at: "2026-12-22T05:34:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 102/96=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.588
chg_30m_pct: -2.588
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.516
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3425 coin

Coin: [[coin-9f27ac8c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 102/96=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $41,763 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 102/96=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.588%, 30m change -2.588%, first touch neither, hypothetical exit F6_TIME -4.516% → LOSS
