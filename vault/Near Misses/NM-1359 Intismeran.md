---
near_miss: "NM-1359"
symbol: "Intismeran"
contract: "0xc900F9Af6C5eee700f2268da8784AB4E1fc98739"
detected_at: "2026-12-17T07:01:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/100=0.93 (need >=2)"
margin_diff: -1.07
margin_diff_pct: -53.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.121
max_drawdown_pct: 0.0
chg_30m_pct: 10.121
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.94
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1359 Intismeran

Coin: [[Intismeran-c9008739]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/100=0.93 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.41 (need >=0.82)
- [[Rule F3]] PASS: liq $31,582 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/100=0.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.121%, max drawdown 0.0%, 30m change 10.121%, first touch neither, hypothetical exit F6_TIME 7.94% → WIN
