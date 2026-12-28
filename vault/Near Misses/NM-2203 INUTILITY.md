---
near_miss: "NM-2203"
symbol: "INUTILITY"
contract: "0x0d96b7971692410A1594d74EBa64532aa152dAaF"
detected_at: "2026-12-19T07:23:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 107/60=1.78 (need >=2)"
margin_diff: -0.217
margin_diff_pct: -10.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.684
chg_30m_pct: -8.684
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.492
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2203 INUTILITY

Coin: [[INUTILITY-0d96daaf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 107/60=1.78 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +1037% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.84 (need >=0.82)
- [[Rule F3]] PASS: liq $34,262 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 107/60=1.78 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.684%, 30m change -8.684%, first touch neither, hypothetical exit F6_TIME -10.492% → LOSS
