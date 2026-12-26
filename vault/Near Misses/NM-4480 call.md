---
near_miss: "NM-4480"
symbol: "call"
contract: "0x9F249B1482F84644Caf693eeBfF5f095dEdcBd67"
detected_at: "2026-12-24T21:24:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/46=1.35 (need >=2)"
margin_diff: -0.652
margin_diff_pct: -32.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.529
max_drawdown_pct: 0.0
chg_30m_pct: 20.701
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.083
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4480 call

Coin: [[call-9f24bd67]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/46=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,822 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/46=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.529%, max drawdown 0.0%, 30m change 20.701%, first touch TP, hypothetical exit TP 21.083% → WIN
