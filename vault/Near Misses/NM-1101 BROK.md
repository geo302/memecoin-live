---
near_miss: "NM-1101"
symbol: "BROK"
contract: "0x5F9Cb03992E5fEC15464c9aC00BEDBc2afEdD068"
detected_at: "2026-12-16T12:30:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/64=1.22 (need >=2)"
margin_diff: -0.781
margin_diff_pct: -39.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.147
max_drawdown_pct: -5.782
chg_30m_pct: 8.147
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.006
hypothetical_outcome: "WIN"
smart_wallet_count: 8
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1101 BROK

Coin: [[BROK-5f9cd068]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/64=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +208% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $34,725 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/64=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.147%, max drawdown -5.782%, 30m change 8.147%, first touch neither, hypothetical exit F6_TIME 6.006% → WIN
