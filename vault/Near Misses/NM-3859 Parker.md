---
near_miss: "NM-3859"
symbol: "Parker"
contract: "0x94cE536E214278fd6b31b10c9D146dFf1555eBD2"
detected_at: "2026-12-23T09:11:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/52=1.35 (need >=2)"
margin_diff: -0.654
margin_diff_pct: -32.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.554
max_drawdown_pct: 0.0
chg_30m_pct: 37.554
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.926
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3859 Parker

Coin: [[Parker-94ceebd2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/52=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $38,383 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/52=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.554%, max drawdown 0.0%, 30m change 37.554%, first touch TP, hypothetical exit TP 29.926% → WIN
