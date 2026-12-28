---
near_miss: "NM-3388"
symbol: "RYOSHI"
contract: "0xbC11Ea8E49A7De6D509A792d25100C178f05e7da"
detected_at: "2026-12-22T03:37:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/57=1.30 (need >=2)"
margin_diff: -0.702
margin_diff_pct: -35.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.063
max_drawdown_pct: 0.0
chg_30m_pct: 0.063
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.919
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3388 RYOSHI

Coin: [[RYOSHI-bc11e7da]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/57=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,495 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/57=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.063%, max drawdown 0.0%, 30m change 0.063%, first touch neither, hypothetical exit F6_TIME -1.919% → LOSS
