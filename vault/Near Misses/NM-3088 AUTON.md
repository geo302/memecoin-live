---
near_miss: "NM-3088"
symbol: "AUTON"
contract: "0xc30c2bAc52ac7dc9630A8E7bC195b434cc2fF4bf"
detected_at: "2026-12-21T08:44:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/76=1.09 (need >=2)"
margin_diff: -0.908
margin_diff_pct: -45.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.109
chg_30m_pct: -6.82
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.81
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3088 AUTON

Coin: [[AUTON-c30cf4bf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/76=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,003 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/76=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.109%, 30m change -6.82%, first touch SL, hypothetical exit STOP -15.81% → LOSS
