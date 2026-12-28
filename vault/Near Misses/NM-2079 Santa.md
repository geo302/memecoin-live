---
near_miss: "NM-2079"
symbol: "Santa"
contract: "0x7163Dc0Fd1A095Cb23F4011e7Ad0b16922a02065"
detected_at: "2026-12-19T01:24:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/76=1.04 (need >=2)"
margin_diff: -0.961
margin_diff_pct: -48.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.672
max_drawdown_pct: 0.0
chg_30m_pct: 31.672
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.064
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2079 Santa

Coin: [[Santa-71632065]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/76=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $35,814 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/76=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.672%, max drawdown 0.0%, 30m change 31.672%, first touch TP, hypothetical exit TP 29.064% → WIN
