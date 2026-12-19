---
near_miss: "NM-1365"
symbol: "Intismeran"
contract: "0x8983E3D0f89f63C13f5cD1d13fC6ebB2432fafc6"
detected_at: "2026-12-17T07:20:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/69=1.12 (need >=2)"
margin_diff: -0.884
margin_diff_pct: -44.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.141
max_drawdown_pct: 0.0
chg_30m_pct: 2.141
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.118
hypothetical_outcome: "WIN"
smart_wallet_count: 45
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1365 Intismeran

Coin: [[Intismeran-8983afc6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/69=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $37,130 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/69=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.141%, max drawdown 0.0%, 30m change 2.141%, first touch neither, hypothetical exit F6_TIME 0.118% → WIN
