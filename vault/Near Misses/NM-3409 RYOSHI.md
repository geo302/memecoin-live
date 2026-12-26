---
near_miss: "NM-3409"
symbol: "RYOSHI"
contract: "0xF63B3cE1582C665e26750cc9aaCCDE877C2a36ed"
detected_at: "2026-12-22T04:49:06-05:00"
failed_check: "F1"
failed_detail: "5m +19.7% (need +50..+300), 1h +1135% (need <= +3500)"
margin_diff: -30.3
margin_diff_pct: -60.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.912
max_drawdown_pct: -33.472
chg_30m_pct: -33.472
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.767
hypothetical_outcome: "LOSS"
smart_wallet_count: 78
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3409 RYOSHI

Coin: [[RYOSHI-f63b36ed]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +19.7% (need +50..+300), 1h +1135% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +19.7% (need +50..+300), 1h +1135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.03 (need >=0.82)
- [[Rule F3]] PASS: liq $62,858 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 708/315=2.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.912%, max drawdown -33.472%, 30m change -33.472%, first touch SL, hypothetical exit STOP -11.767% → LOSS
