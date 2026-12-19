---
near_miss: "NM-1462"
symbol: "BABYPINO"
contract: "0xDfCB087C63FFc7C88070c83c5bb02985b304315A"
detected_at: "2026-12-17T13:14:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 99/92=1.08 (need >=2)"
margin_diff: -0.924
margin_diff_pct: -46.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.75
max_drawdown_pct: 0.0
chg_30m_pct: 1.75
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.265
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1462 BABYPINO

Coin: [[BABYPINO-dfcb315a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 99/92=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +257% (need +50..+300), 1h +257% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $42,328 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 99/92=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.75%, max drawdown 0.0%, 30m change 1.75%, first touch neither, hypothetical exit F6_TIME -0.265% → LOSS
