---
near_miss: "NM-1849"
symbol: "ZOO"
contract: "0x64c364488B226dBFb0F257b620d5d2db3Ced1D62"
detected_at: "2026-12-18T14:14:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/84=1.10 (need >=2)"
margin_diff: -0.905
margin_diff_pct: -45.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.407
chg_30m_pct: -4.407
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.3
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1849 ZOO

Coin: [[ZOO-64c31d62]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/84=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $41,486 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/84=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.407%, 30m change -4.407%, first touch neither, hypothetical exit F6_TIME -6.3% → LOSS
