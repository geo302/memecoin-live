---
near_miss: "NM-5123"
symbol: "Happyfeet"
contract: "0x013c2a3b3c71f9dc48ae14d6fe7969f5079943c6"
detected_at: "2026-12-26T11:59:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/47=1.72 (need >=2)"
margin_diff: -0.277
margin_diff_pct: -13.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.405
max_drawdown_pct: -38.03
chg_30m_pct: 46.405
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -39.257
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5123 Happyfeet

Coin: [[Happyfeet-013c43c6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/47=1.72 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186.66% (need +50..+300), 1h +186.66% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $37,530 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/47=1.72 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.405%, max drawdown -38.03%, 30m change 46.405%, first touch SL, hypothetical exit STOP -39.257% → LOSS
