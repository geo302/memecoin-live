---
near_miss: "NM-3145"
symbol: "Bears"
contract: "0x6115A7e1c99D7E3559CFd84E9A49Bd5C5240a230"
detected_at: "2026-12-21T12:14:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/116=1.07 (need >=2)"
margin_diff: -0.931
margin_diff_pct: -46.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.675
max_drawdown_pct: 0.0
chg_30m_pct: 9.675
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.504
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3145 Bears

Coin: [[Bears-6115a230]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/116=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $37,381 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/116=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.675%, max drawdown 0.0%, 30m change 9.675%, first touch neither, hypothetical exit F6_TIME 7.504% → WIN
