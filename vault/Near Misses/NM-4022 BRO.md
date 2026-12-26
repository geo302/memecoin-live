---
near_miss: "NM-4022"
symbol: "BRO"
contract: "0xecc333f78b7B4b9652A4aD9B83339462279853Cb"
detected_at: "2026-12-23T19:41:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/64=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.205
max_drawdown_pct: -7.205
chg_30m_pct: -7.205
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -9.042
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4022 BRO

Coin: [[BRO-ecc353cb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/64=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +240% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $42,441 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/64=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.205%, max drawdown -7.205%, 30m change -7.205%, first touch neither, hypothetical exit BREAKEVEN -9.042% → LOSS
