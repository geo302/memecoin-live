---
near_miss: "NM-4309"
symbol: "FCR"
contract: "0xF6d7eD99aeEA487C5ea44859407d2394E72c7771"
detected_at: "2026-12-24T11:49:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/63=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.135
max_drawdown_pct: 0.0
chg_30m_pct: 13.135
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.895
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4309 FCR

Coin: [[FCR-f6d77771]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/63=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +234% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $43,541 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/63=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.135%, max drawdown 0.0%, 30m change 13.135%, first touch neither, hypothetical exit TIME_30M 10.895% → WIN
