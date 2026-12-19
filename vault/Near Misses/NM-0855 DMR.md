---
near_miss: "NM-0855"
symbol: "DMR"
contract: "0xcc03910650D19908A38fB26D8c9BbE6716090E41"
detected_at: "2026-12-15T16:10:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/80=1.07 (need >=2)"
margin_diff: -0.925
margin_diff_pct: -46.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.108
chg_30m_pct: -5.108
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.988
hypothetical_outcome: "LOSS"
smart_wallet_count: 6
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0855 DMR

Coin: [[DMR-cc030e41]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/80=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $34,752 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/80=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.108%, 30m change -5.108%, first touch neither, hypothetical exit F6_TIME -6.988% → LOSS
