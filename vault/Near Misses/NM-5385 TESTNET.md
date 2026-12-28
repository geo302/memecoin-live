---
near_miss: "NM-5385"
symbol: "TESTNET"
contract: "0xac169d8Cfc2FdC6bDA7BfB1E1f5f97e88Af911db"
detected_at: "2026-12-27T03:22:43-05:00"
failed_check: "F1"
failed_detail: "5m +338% (need +50..+300), 1h +338% (need <= +3500)"
margin_diff: 38.0
margin_diff_pct: 12.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.455
max_drawdown_pct: -2.421
chg_30m_pct: 7.455
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.327
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5385 TESTNET

Coin: [[TESTNET-ac1611db]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +338% (need +50..+300), 1h +338% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +338% (need +50..+300), 1h +338% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $21,667 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 67/30=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.455%, max drawdown -2.421%, 30m change 7.455%, first touch neither, hypothetical exit F6_TIME 5.327% → WIN
