---
near_miss: "NM-1575"
symbol: "Ollie"
contract: "0xe5870D2360E2878189dD722b10a7399d26F20B07"
detected_at: "2026-12-17T19:46:28-05:00"
failed_check: "F1"
failed_detail: "5m +8.71% (need +50..+300), 1h +1179% (need <= +3500)"
margin_diff: -41.29
margin_diff_pct: -82.58
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -32.777
chg_30m_pct: -32.562
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.651
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-1575 Ollie

Coin: [[Ollie-e5870b07]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +8.71% (need +50..+300), 1h +1179% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +8.71% (need +50..+300), 1h +1179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.22 (need >=0.82)
- [[Rule F3]] PASS: liq $89,295 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 683/341=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -32.777%, 30m change -32.562%, first touch SL, hypothetical exit STOP -18.651% → LOSS
