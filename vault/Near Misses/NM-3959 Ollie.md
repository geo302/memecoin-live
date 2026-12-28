---
near_miss: "NM-3959"
symbol: "Ollie"
contract: "0xe19230353e7cB650dBeea47Dc0BFC933507Aa340"
detected_at: "2026-12-23T15:30:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/73=1.23 (need >=2)"
margin_diff: -0.767
margin_diff_pct: -38.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.487
max_drawdown_pct: 0.0
chg_30m_pct: 4.487
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.418
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3959 Ollie

Coin: [[Ollie-e192a340]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/73=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] PASS: liq $39,570 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/73=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.487%, max drawdown 0.0%, 30m change 4.487%, first touch neither, hypothetical exit F6_TIME 2.418% → WIN
