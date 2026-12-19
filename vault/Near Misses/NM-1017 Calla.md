---
near_miss: "NM-1017"
symbol: "Calla"
contract: "0xdc58cD18293cAbe230aeF6ee5fB03725Dff6d837"
detected_at: "2026-12-16T04:50:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/70=1.23 (need >=2)"
margin_diff: -0.771
margin_diff_pct: -38.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.685
max_drawdown_pct: 0.0
chg_30m_pct: 0.627
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.366
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1017 Calla

Coin: [[Calla-dc58d837]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/70=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $34,375 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/70=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.685%, max drawdown 0.0%, 30m change 0.627%, first touch neither, hypothetical exit F6_TIME -1.366% → LOSS
