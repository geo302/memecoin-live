---
near_miss: "NM-2728"
symbol: "FRT"
contract: "0xDd493DB5692A1EF73f20731E70F0e59A71b88994"
detected_at: "2026-12-20T10:34:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/71=1.06 (need >=2)"
margin_diff: -0.944
margin_diff_pct: -47.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.269
max_drawdown_pct: 0.0
chg_30m_pct: 54.269
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.311
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2728 FRT

Coin: [[FRT-dd498994]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/71=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $37,336 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/71=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.269%, max drawdown 0.0%, 30m change 54.269%, first touch TP, hypothetical exit TP 45.311% → WIN
