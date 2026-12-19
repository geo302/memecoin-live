---
near_miss: "NM-1496"
symbol: "Santa"
contract: "0x00CbF88CB261CBc97d4f14031212b0d6a1b46364"
detected_at: "2026-12-17T15:14:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/58=1.67 (need >=2)"
margin_diff: -0.328
margin_diff_pct: -16.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.258
chg_30m_pct: -1.086
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.045
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1496 Santa

Coin: [[Santa-00cb6364]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/58=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +604% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.71 (need >=0.82)
- [[Rule F3]] PASS: liq $25,683 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/58=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.258%, 30m change -1.086%, first touch neither, hypothetical exit F6_TIME -3.045% → LOSS
