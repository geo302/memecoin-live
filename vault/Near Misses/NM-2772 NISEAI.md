---
near_miss: "NM-2772"
symbol: "NISEAI"
contract: "0x17423B98Cb1Fb424b912884352f31b132a96C1B8"
detected_at: "2026-12-20T12:33:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 158/133=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.833
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.163
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2772 NISEAI

Coin: [[NISEAI-1742c1b8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 158/133=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +1003% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.78 (need >=0.82)
- [[Rule F3]] PASS: liq $33,482 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 158/133=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.0%, max drawdown 0.0%, 30m change 0.833%, first touch neither, hypothetical exit F6_TIME -1.163% → LOSS
