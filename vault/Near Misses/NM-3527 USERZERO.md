---
near_miss: "NM-3527"
symbol: "USERZERO"
contract: "0x280F26B1DDD410Fa5F8C688668E564c210eEf9dA"
detected_at: "2026-12-22T12:00:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/55=1.29 (need >=2)"
margin_diff: -0.709
margin_diff_pct: -35.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.864
max_drawdown_pct: -7.403
chg_30m_pct: -7.403
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.236
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3527 USERZERO

Coin: [[USERZERO-280ff9da]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/55=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $37,861 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/55=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.864%, max drawdown -7.403%, 30m change -7.403%, first touch neither, hypothetical exit F6_TIME -9.236% → LOSS
