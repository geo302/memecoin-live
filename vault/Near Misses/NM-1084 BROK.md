---
near_miss: "NM-1084"
symbol: "BROK"
contract: "0x58c288caD3C65AE6ea485B3Cc8A5457370BA37a0"
detected_at: "2026-12-16T10:52:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/73=1.10 (need >=2)"
margin_diff: -0.904
margin_diff_pct: -45.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.814
max_drawdown_pct: -3.257
chg_30m_pct: -3.257
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.173
hypothetical_outcome: "LOSS"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1084 BROK

Coin: [[BROK-58c237a0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/73=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $32,762 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/73=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.814%, max drawdown -3.257%, 30m change -3.257%, first touch neither, hypothetical exit F6_TIME -5.173% → LOSS
