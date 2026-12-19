---
near_miss: "NM-1216"
symbol: "Pablito"
contract: "0x3B5b906257E2Cd29D01bF198b022cB24DBac4963"
detected_at: "2026-12-16T21:13:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/67=1.18 (need >=2)"
margin_diff: -0.821
margin_diff_pct: -41.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.003
max_drawdown_pct: 0.0
chg_30m_pct: 6.003
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.904
hypothetical_outcome: "WIN"
smart_wallet_count: 39
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1216 Pablito

Coin: [[Pablito-3b5b4963]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/67=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,470 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/67=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.003%, max drawdown 0.0%, 30m change 6.003%, first touch neither, hypothetical exit F6_TIME 3.904% → WIN
