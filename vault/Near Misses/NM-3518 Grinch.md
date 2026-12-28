---
near_miss: "NM-3518"
symbol: "Grinch"
contract: "0x400d670D36eff9b1e8f97e58FCe5B20C6E5A457F"
detected_at: "2026-12-22T11:26:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 56/51=1.10 (need >=2)"
margin_diff: -0.902
margin_diff_pct: -45.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.611
max_drawdown_pct: -0.653
chg_30m_pct: 11.611
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.401
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3518 Grinch

Coin: [[Grinch-400d457f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 56/51=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $34,909 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 56/51=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.611%, max drawdown -0.653%, 30m change 11.611%, first touch neither, hypothetical exit TIME_30M 9.401% → WIN
