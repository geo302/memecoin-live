---
near_miss: "NM-0328"
symbol: "CHIPS"
contract: "0x9F08962317aD565592581FF14509424FCe6A4777"
detected_at: "2026-12-09T09:43:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.189
margin_diff_pct: -23.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.391
max_drawdown_pct: 0.0
chg_30m_pct: 9.391
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.225
hypothetical_outcome: "WIN"
smart_wallet_count: 49
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0328 CHIPS

Coin: [[CHIPS-9f084777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +103% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $21,490 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/42=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 9.391%, max drawdown 0.0%, 30m change 9.391%, first touch neither, hypothetical exit F6_TIME 7.225% → WIN
