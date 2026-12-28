---
near_miss: "NM-0216"
symbol: "COOL"
contract: "0xD55E3D556FCc677abbF60579313A4e745969e777"
detected_at: "2026-12-07T18:13:22-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.213
margin_diff_pct: -25.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.321
max_drawdown_pct: 0.0
chg_30m_pct: 6.321
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.216
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0216 COOL

Coin: [[COOL-d55ee777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +99.82% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,313 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 84/41=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.321%, max drawdown 0.0%, 30m change 6.321%, first touch neither, hypothetical exit F6_TIME 4.216% → WIN
