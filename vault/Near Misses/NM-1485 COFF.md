---
near_miss: "NM-1485"
symbol: "COFF"
contract: "0x41F3F1F44486955BDb5b47F63256aaa4FDfEfEbc"
detected_at: "2026-12-17T14:32:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/55=1.56 (need >=2)"
margin_diff: -0.436
margin_diff_pct: -21.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.47
chg_30m_pct: -2.47
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.402
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1485 COFF

Coin: [[COFF-41f3febc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/55=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +285% (need +50..+300), 1h +597% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.37 (need >=0.82)
- [[Rule F3]] PASS: liq $25,483 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/55=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.47%, 30m change -2.47%, first touch neither, hypothetical exit F6_TIME -4.402% → LOSS
