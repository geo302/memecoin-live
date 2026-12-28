---
near_miss: "NM-1552"
symbol: "e/opt"
contract: "0x347947758dd2955F2F15ECC00639b71a1Cd9208f"
detected_at: "2026-12-17T18:27:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 99/62=1.60 (need >=2)"
margin_diff: -0.403
margin_diff_pct: -20.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1552 eopt

Coin: [[eopt-3479208f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 99/62=1.60 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +106% (need +50..+300), 1h +602% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.55 (need >=0.82)
- [[Rule F3]] PASS: liq $25,076 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 99/62=1.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
