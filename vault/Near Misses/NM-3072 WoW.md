---
near_miss: "NM-3072"
symbol: "WoW"
contract: "0x7471A9873f6Fea8746416786EC9cb4E365185F28"
detected_at: "2026-12-21T07:30:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/71=1.08 (need >=2)"
margin_diff: -0.915
margin_diff_pct: -45.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.301
max_drawdown_pct: 0.0
chg_30m_pct: 5.301
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.216
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3072 WoW

Coin: [[WoW-74715f28]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/71=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $37,085 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/71=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.301%, max drawdown 0.0%, 30m change 5.301%, first touch neither, hypothetical exit F6_TIME 3.216% → WIN
