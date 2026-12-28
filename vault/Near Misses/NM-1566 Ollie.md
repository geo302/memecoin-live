---
near_miss: "NM-1566"
symbol: "Ollie"
contract: "0x669639d0A7a98517028cae6bEB57Cdc2F88bc43c"
detected_at: "2026-12-17T19:13:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/79=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.508
chg_30m_pct: -0.508
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.478
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1566 Ollie

Coin: [[Ollie-6696c43c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/79=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +262% (need +50..+300), 1h +262% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $41,485 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/79=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.508%, 30m change -0.508%, first touch neither, hypothetical exit F6_TIME -2.478% → LOSS
