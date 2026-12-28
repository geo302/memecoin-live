---
near_miss: "NM-0673"
symbol: "PAUSEANIMA"
contract: "0x9AA1A0104D5dFDc61a214FEA0e592497E67631dB"
detected_at: "2026-12-14T00:08:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/47=1.62 (need >=2)"
margin_diff: -0.383
margin_diff_pct: -19.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0673 PAUSEANIMA

Coin: [[PAUSEANIMA-9aa131db]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/47=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +631% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $25,924 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/47=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
