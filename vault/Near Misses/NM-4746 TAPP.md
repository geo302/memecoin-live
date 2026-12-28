---
near_miss: "NM-4746"
symbol: "TAPP"
contract: "0xa311090E794e02a2578D01c87C0e5523a0261768"
detected_at: "2026-12-25T14:42:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/52=1.37 (need >=2)"
margin_diff: -0.635
margin_diff_pct: -31.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.162
max_drawdown_pct: 0.0
chg_30m_pct: 17.715
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.723
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4746 TAPP

Coin: [[TAPP-a3111768]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/52=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $42,352 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/52=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.162%, max drawdown 0.0%, 30m change 17.715%, first touch TP, hypothetical exit TP 20.723% → WIN
