---
near_miss: "NM-1598"
symbol: "HAMI"
contract: "0x97e278C22A471FE56F67Eb5aD49F73a271c41d66"
detected_at: "2026-12-17T21:27:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/66=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.921
max_drawdown_pct: 0.0
chg_30m_pct: 1.921
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.097
hypothetical_outcome: "LOSS"
smart_wallet_count: 9
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1598 HAMI

Coin: [[HAMI-97e21d66]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/66=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,044 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/66=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.921%, max drawdown 0.0%, 30m change 1.921%, first touch neither, hypothetical exit F6_TIME -0.097% → LOSS
