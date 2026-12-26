---
near_miss: "NM-3529"
symbol: "USERZERO"
contract: "0xd7cDE20b50cC1E590d221972F307cA8eFE166C48"
detected_at: "2026-12-22T12:10:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/65=1.28 (need >=2)"
margin_diff: -0.723
margin_diff_pct: -36.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.273
chg_30m_pct: -1.273
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.228
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3529 USERZERO

Coin: [[USERZERO-d7cd6c48]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/65=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $39,930 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/65=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.273%, 30m change -1.273%, first touch neither, hypothetical exit F6_TIME -3.228% → LOSS
