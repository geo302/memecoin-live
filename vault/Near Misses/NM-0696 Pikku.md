---
near_miss: "NM-0696"
symbol: "Pikku"
contract: "0x6d6B45B94344b58A012e1c1bF142e672F056D11B"
detected_at: "2026-12-14T03:13:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/42=1.95 (need >=2)"
margin_diff: -0.048
margin_diff_pct: -2.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0696 Pikku

Coin: [[Pikku-6d6bd11b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/42=1.95 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +595% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.39 (need >=0.82)
- [[Rule F3]] PASS: liq $25,495 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/42=1.95 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
