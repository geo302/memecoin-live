---
near_miss: "NM-4410"
symbol: "Desk"
contract: "0x310095990b87Ab929c5f4e1cc2Cfe218c52617E3"
detected_at: "2026-12-24T17:29:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/54=1.26 (need >=2)"
margin_diff: -0.741
margin_diff_pct: -37.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.941
max_drawdown_pct: 0.0
chg_30m_pct: 24.984
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.15
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4410 Desk

Coin: [[Desk-310017e3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/54=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $38,474 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/54=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.941%, max drawdown 0.0%, 30m change 24.984%, first touch TP, hypothetical exit TP 38.15% → WIN
