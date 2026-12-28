---
near_miss: "NM-2430"
symbol: "OSTR"
contract: "0xa5cba29b72daF6E2D9c1Bd72Be4645D3FFC43c74"
detected_at: "2026-12-19T18:48:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 116/93=1.25 (need >=2)"
margin_diff: -0.753
margin_diff_pct: -37.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2430 OSTR

Coin: [[OSTR-a5cb3c74]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 116/93=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +740% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.78 (need >=0.82)
- [[Rule F3]] PASS: liq $29,464 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 116/93=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
