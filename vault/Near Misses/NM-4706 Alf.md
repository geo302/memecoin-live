---
near_miss: "NM-4706"
symbol: "Alf"
contract: "0xe590b3D2b176063393136Ca0dAa651dBA2019F76"
detected_at: "2026-12-25T11:13:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/50=1.24 (need >=2)"
margin_diff: -0.76
margin_diff_pct: -38.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.856
max_drawdown_pct: 0.0
chg_30m_pct: 13.987
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.73
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4706 Alf

Coin: [[Alf-e5909f76]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/50=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $39,797 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/50=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.856%, max drawdown 0.0%, 30m change 13.987%, first touch neither, hypothetical exit TIME_30M 11.73% → WIN
