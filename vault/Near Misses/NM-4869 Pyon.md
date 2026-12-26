---
near_miss: "NM-4869"
symbol: "Pyon"
contract: "0x23FeF3e6E3e81FF736a07C13Ca4D23d6C6DbCfC3"
detected_at: "2026-12-25T21:32:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 127/100=1.27 (need >=2)"
margin_diff: -0.73
margin_diff_pct: -36.5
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
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4869 Pyon

Coin: [[Pyon-23fecfc3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 127/100=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +560% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.45 (need >=0.82)
- [[Rule F3]] PASS: liq $26,613 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 127/100=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
