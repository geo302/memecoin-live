---
near_miss: "NM-0785"
symbol: "Looksmaxin"
contract: "0x352a50a6eb506f1F30C7DA118a702CA40aB70aF5"
detected_at: "2026-12-15T10:20:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/74=1.18 (need >=2)"
margin_diff: -0.824
margin_diff_pct: -41.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.493
max_drawdown_pct: -4.085
chg_30m_pct: 15.493
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.206
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0785 Looksmaxin

Coin: [[Looksmaxin-352a0af5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/74=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $34,289 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/74=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.493%, max drawdown -4.085%, 30m change 15.493%, first touch neither, hypothetical exit TIME_30M 13.206% → WIN
