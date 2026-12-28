---
near_miss: "NM-2854"
symbol: "FROGBOY"
contract: "0x3D8736a53Ff7ab7C79cF1ABdb1387f52542eBC9c"
detected_at: "2026-12-20T16:00:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/63=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.149
max_drawdown_pct: 0.0
chg_30m_pct: 27.149
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.631
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2854 FROGBOY

Coin: [[FROGBOY-3d87bc9c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/63=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,011 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/63=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.149%, max drawdown 0.0%, 30m change 27.149%, first touch TP, hypothetical exit TP 24.631% → WIN
