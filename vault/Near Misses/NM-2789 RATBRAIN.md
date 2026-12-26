---
near_miss: "NM-2789"
symbol: "RATBRAIN"
contract: "0x5143C950025dDc9a1b9801A68418BbAD353de57E"
detected_at: "2026-12-20T13:15:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 117/96=1.22 (need >=2)"
margin_diff: -0.781
margin_diff_pct: -39.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.961
max_drawdown_pct: -24.059
chg_30m_pct: 1.961
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -25.563
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2789 RATBRAIN

Coin: [[RATBRAIN-5143e57e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 117/96=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +1058% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.57 (need >=0.82)
- [[Rule F3]] PASS: liq $34,170 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 117/96=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.961%, max drawdown -24.059%, 30m change 1.961%, first touch SL, hypothetical exit STOP -25.563% → LOSS
