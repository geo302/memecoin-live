---
near_miss: "NM-1218"
symbol: "Pablito"
contract: "0xbA839b9efCd1417E41D4e7066A62a706A9dB4461"
detected_at: "2026-12-16T21:25:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/74=1.16 (need >=2)"
margin_diff: -0.838
margin_diff_pct: -41.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.808
chg_30m_pct: -10.808
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.574
hypothetical_outcome: "LOSS"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1218 Pablito

Coin: [[Pablito-ba834461]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/74=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +258% (need +50..+300), 1h +258% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $39,539 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/74=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.808%, 30m change -10.808%, first touch SL, hypothetical exit STOP -12.574% → LOSS
