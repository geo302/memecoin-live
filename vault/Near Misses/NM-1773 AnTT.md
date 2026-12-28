---
near_miss: "NM-1773"
symbol: "AnTT"
contract: "0x19813b08B5a687Ab53020119130350892d9fb63d"
detected_at: "2026-12-18T10:04:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/78=1.19 (need >=2)"
margin_diff: -0.808
margin_diff_pct: -40.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.332
max_drawdown_pct: 0.0
chg_30m_pct: 16.332
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.028
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1773 AnTT

Coin: [[AnTT-1981b63d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/78=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +244% (need +50..+300), 1h +244% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $40,858 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/78=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.332%, max drawdown 0.0%, 30m change 16.332%, first touch neither, hypothetical exit TIME_30M 14.028% → WIN
