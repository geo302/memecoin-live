---
near_miss: "NM-2043"
symbol: "Santa"
contract: "0x39689002D5634f322c3f580960ed7fe233A8da73"
detected_at: "2026-12-19T00:05:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 114/73=1.56 (need >=2)"
margin_diff: -0.438
margin_diff_pct: -21.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.409
max_drawdown_pct: 0.0
chg_30m_pct: 10.409
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.223
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2043 Santa

Coin: [[Santa-3968da73]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 114/73=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +555% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.78 (need >=0.82)
- [[Rule F3]] PASS: liq $25,915 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 114/73=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.409%, max drawdown 0.0%, 30m change 10.409%, first touch neither, hypothetical exit F6_TIME 8.223% → WIN
