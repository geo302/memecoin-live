---
near_miss: "NM-1232"
symbol: "POICHONK"
contract: "0x1484cD17795630857bb6c678Ddc7fB50db390dAA"
detected_at: "2026-12-16T22:20:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/59=1.29 (need >=2)"
margin_diff: -0.712
margin_diff_pct: -35.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.881
max_drawdown_pct: 0.0
chg_30m_pct: 12.881
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.646
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1232 POICHONK

Coin: [[POICHONK-14840daa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/59=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $35,149 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/59=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.881%, max drawdown 0.0%, 30m change 12.881%, first touch neither, hypothetical exit TIME_30M 10.646% → WIN
