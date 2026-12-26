---
near_miss: "NM-4915"
symbol: "NEWEDEN"
contract: "0xDda61BaC2D5B5BA5c43230213f6360cCF89b2bA3"
detected_at: "2026-12-25T23:40:47-05:00"
failed_check: "F1"
failed_detail: "5m +41.21% (need +50..+300), 1h +631% (need <= +3500)"
margin_diff: -8.79
margin_diff_pct: -17.58
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.6
max_drawdown_pct: -54.85
chg_30m_pct: -54.85
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.096
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-4915 NEWEDEN

Coin: [[NEWEDEN-dda62ba3]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +41.21% (need +50..+300), 1h +631% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +41.21% (need +50..+300), 1h +631% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.22 (need >=0.82)
- [[Rule F3]] PASS: liq $57,636 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 313/141=2.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 9.6%, max drawdown -54.85%, 30m change -54.85%, first touch SL, hypothetical exit STOP -12.096% → LOSS
