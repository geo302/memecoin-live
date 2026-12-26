---
near_miss: "NM-1405"
symbol: "Raul"
contract: "0x428f0396cE8529465e2c1258eE04535c5b1073ba"
detected_at: "2026-12-17T09:40:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/92=0.96 (need >=2)"
margin_diff: -1.043
margin_diff_pct: -52.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.889
max_drawdown_pct: 0.0
chg_30m_pct: 11.889
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.673
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1405 Raul

Coin: [[Raul-428f73ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/92=0.96 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] PASS: liq $33,973 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/92=0.96 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.889%, max drawdown 0.0%, 30m change 11.889%, first touch neither, hypothetical exit TIME_30M 9.673% → WIN
