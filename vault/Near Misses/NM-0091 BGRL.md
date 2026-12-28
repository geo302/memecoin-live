---
near_miss: "NM-0091"
symbol: "BGRL"
contract: "0xa5e57C91986BDc6c1cCAaD63Bc667095e2253786"
detected_at: "2026-12-01T14:17:44-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.53 (need >=0.82)"
margin_diff: -0.287
margin_diff_pct: -35.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.776
max_drawdown_pct: -30.745
chg_30m_pct: -30.567
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.245
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0091 BGRL

Coin: [[BGRL-a5e53786]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.53 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +54.64% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.53 (need >=0.82)
- [[Rule F3]] PASS: liq $62,988 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 213/84=2.54 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.776%, max drawdown -30.745%, 30m change -30.567%, first touch TP, hypothetical exit TP 25.245% → WIN
