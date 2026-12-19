---
near_miss: "NM-1013"
symbol: "Calla"
contract: "0xe12A4c8bd21E21E5DA8C0b9B91AfF6b0fe7D5f09"
detected_at: "2026-12-16T04:25:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/66=1.23 (need >=2)"
margin_diff: -0.773
margin_diff_pct: -38.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.271
chg_30m_pct: -9.271
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.067
hypothetical_outcome: "LOSS"
smart_wallet_count: 2
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1013 Calla

Coin: [[Calla-e12a5f09]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/66=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $36,419 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/66=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.271%, 30m change -9.271%, first touch SL, hypothetical exit STOP -11.067% → LOSS
