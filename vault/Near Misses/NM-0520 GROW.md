---
near_miss: "NM-0520"
symbol: "GROW"
contract: "0x75Ca4ABa7d203eCE5EEd7443Da0ce4e2E4ee23c5"
detected_at: "2026-12-12T18:51:27-05:00"
failed_check: "F1"
failed_detail: "5m +540% (need +50..+300), 1h +540% (need <= +3500)"
margin_diff: 240.0
margin_diff_pct: 80.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.285
max_drawdown_pct: -24.54
chg_30m_pct: 0.579
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -26.035
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0520 GROW

Coin: [[GROW-75ca23c5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +540% (need +50..+300), 1h +540% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +540% (need +50..+300), 1h +540% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $23,968 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 50/24=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.285%, max drawdown -24.54%, 30m change 0.579%, first touch SL, hypothetical exit STOP -26.035% → LOSS
