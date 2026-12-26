---
near_miss: "NM-2519"
symbol: "INSTAR"
contract: "0x9B567E4010fB701432580b1a36DfB6a1517dB975"
detected_at: "2026-12-19T23:16:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 125/95=1.32 (need >=2)"
margin_diff: -0.684
margin_diff_pct: -34.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.327
max_drawdown_pct: 0.0
chg_30m_pct: 0.327
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.66
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2519 INSTAR

Coin: [[INSTAR-9b56b975]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 125/95=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +1027% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.76 (need >=0.82)
- [[Rule F3]] PASS: liq $33,727 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 125/95=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.327%, max drawdown 0.0%, 30m change 0.327%, first touch neither, hypothetical exit F6_TIME -1.66% → LOSS
