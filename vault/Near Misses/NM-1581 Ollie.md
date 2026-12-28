---
near_miss: "NM-1581"
symbol: "Ollie"
contract: "0x28372043a5642d18E60a06FbDD5BeCE603B7e039"
detected_at: "2026-12-17T20:05:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/54=1.59 (need >=2)"
margin_diff: -0.407
margin_diff_pct: -20.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.857
chg_30m_pct: -2.02
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.96
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1581 Ollie

Coin: [[Ollie-2837e039]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/54=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +611% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.46 (need >=0.82)
- [[Rule F3]] PASS: liq $25,180 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/54=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.857%, 30m change -2.02%, first touch neither, hypothetical exit F6_TIME -3.96% → LOSS
