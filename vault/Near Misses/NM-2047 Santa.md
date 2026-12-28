---
near_miss: "NM-2047"
symbol: "Santa"
contract: "0x9eEA3F89539Aca6C4fDDB790061A9b4E0d4595e1"
detected_at: "2026-12-19T00:15:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 125/78=1.60 (need >=2)"
margin_diff: -0.397
margin_diff_pct: -19.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.082
max_drawdown_pct: -3.931
chg_30m_pct: 0.082
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.9
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2047 Santa

Coin: [[Santa-9eea95e1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 125/78=1.60 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+300), 1h +643% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.81 (need >=0.82)
- [[Rule F3]] PASS: liq $27,550 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 125/78=1.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.082%, max drawdown -3.931%, 30m change 0.082%, first touch neither, hypothetical exit F6_TIME -1.9% → LOSS
