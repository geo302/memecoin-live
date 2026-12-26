---
near_miss: "NM-2763"
symbol: "NISEAI"
contract: "0xE36A886D51F14C1b6b0F2ebC095334D73cbE9Aff"
detected_at: "2026-12-20T12:10:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/83=1.02 (need >=2)"
margin_diff: -0.976
margin_diff_pct: -48.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.73
chg_30m_pct: -1.203
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.16
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2763 NISEAI

Coin: [[NISEAI-e36a9aff]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/83=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $39,314 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/83=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.73%, 30m change -1.203%, first touch neither, hypothetical exit F6_TIME -3.16% → LOSS
