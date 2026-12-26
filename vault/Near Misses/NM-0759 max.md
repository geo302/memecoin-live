---
near_miss: "NM-0759"
symbol: "max"
contract: "0xE669AEB3F3f5D31cab004699684047125934E0C9"
detected_at: "2026-12-15T08:15:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/84=1.02 (need >=2)"
margin_diff: -0.976
margin_diff_pct: -48.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.632
max_drawdown_pct: -0.703
chg_30m_pct: 0.632
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.36
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0759 max

Coin: [[max-e669e0c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/84=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $34,652 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/84=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.632%, max drawdown -0.703%, 30m change 0.632%, first touch neither, hypothetical exit F6_TIME -1.36% → LOSS
