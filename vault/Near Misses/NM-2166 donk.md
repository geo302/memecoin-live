---
near_miss: "NM-2166"
symbol: "donk"
contract: "0xd1BE55429245F094C8F4377174fc3b41621d1B68"
detected_at: "2026-12-19T05:36:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/58=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.745
max_drawdown_pct: 0.0
chg_30m_pct: 21.745
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.334
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2166 donk

Coin: [[donk-d1be1b68]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/58=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,301 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/58=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.745%, max drawdown 0.0%, 30m change 21.745%, first touch TP, hypothetical exit TP 19.334% → WIN
