---
near_miss: "NM-0608"
symbol: "FUCKOFF"
contract: "0x3751afe778887f3b13e83D458492F201895C098b"
detected_at: "2026-12-13T08:31:03-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.72 (need >=0.82)"
margin_diff: -0.095
margin_diff_pct: -11.59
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
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0608 FUCKOFF

Coin: [[FUCKOFF-3751098b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.72 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +477% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.72 (need >=0.82)
- [[Rule F3]] PASS: liq $23,025 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 50/25=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
