---
near_miss: "NM-3044"
symbol: "COLONY"
contract: "0x018012855c7821DD3923906F38Da2dFd8A4B0E89"
detected_at: "2026-12-21T05:47:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/65=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.848
max_drawdown_pct: 0.0
chg_30m_pct: 25.809
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.316
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3044 COLONY

Coin: [[COLONY-01800e89]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/65=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $35,746 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/65=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.848%, max drawdown 0.0%, 30m change 25.809%, first touch TP, hypothetical exit TP 25.316% → WIN
