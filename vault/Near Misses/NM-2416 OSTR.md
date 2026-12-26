---
near_miss: "NM-2416"
symbol: "OSTR"
contract: "0x7df4115e2661d6170AA9aBc2528629fE77eD59c1"
detected_at: "2026-12-19T18:05:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/88=1.08 (need >=2)"
margin_diff: -0.92
margin_diff_pct: -46.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.0
max_drawdown_pct: 0.0
chg_30m_pct: 20.0
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.624
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2416 OSTR

Coin: [[OSTR-7df459c1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/88=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $43,841 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/88=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.0%, max drawdown 0.0%, 30m change 20.0%, first touch neither, hypothetical exit TIME_30M 17.624% → WIN
