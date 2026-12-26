---
near_miss: "NM-1120"
symbol: "ZOO"
contract: "0x925F703976662D500907058058DF56202F43C416"
detected_at: "2026-12-16T13:50:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/71=1.14 (need >=2)"
margin_diff: -0.859
margin_diff_pct: -42.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.673
max_drawdown_pct: 0.0
chg_30m_pct: 24.673
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.204
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1120 ZOO

Coin: [[ZOO-925fc416]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/71=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,047 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/71=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.673%, max drawdown 0.0%, 30m change 24.673%, first touch TP, hypothetical exit TP 22.204% → WIN
