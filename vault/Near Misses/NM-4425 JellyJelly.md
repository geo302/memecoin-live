---
near_miss: "NM-4425"
symbol: "JellyJelly"
contract: "0x96475Bce3dA67FB940981b366Bb22269A313aA1B"
detected_at: "2026-12-24T18:13:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/57=1.18 (need >=2)"
margin_diff: -0.825
margin_diff_pct: -41.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.853
max_drawdown_pct: 0.0
chg_30m_pct: 59.853
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 56.688
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4425 JellyJelly

Coin: [[JellyJelly-9647aa1b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/57=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,731 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/57=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 59.853%, max drawdown 0.0%, 30m change 59.853%, first touch TP, hypothetical exit TP 56.688% → WIN
