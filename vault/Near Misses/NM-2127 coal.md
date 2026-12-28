---
near_miss: "NM-2127"
symbol: "coal"
contract: "0x65D710dD0EAf1cbC01C565b68fD7b473E31c87aD"
detected_at: "2026-12-19T03:53:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/59=1.22 (need >=2)"
margin_diff: -0.78
margin_diff_pct: -39.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.818
max_drawdown_pct: 0.0
chg_30m_pct: 26.818
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.307
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2127 coal

Coin: [[coal-65d787ad]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/59=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $38,649 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/59=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.818%, max drawdown 0.0%, 30m change 26.818%, first touch TP, hypothetical exit TP 24.307% → WIN
