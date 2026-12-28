---
near_miss: "NM-2972"
symbol: "SOLC"
contract: "0x19eDaC7e141FaedCD29B77636C66fB9FE5dD670f"
detected_at: "2026-12-20T23:30:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/73=1.25 (need >=2)"
margin_diff: -0.753
margin_diff_pct: -37.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.601
max_drawdown_pct: -7.33
chg_30m_pct: -7.33
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.165
hypothetical_outcome: "LOSS"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2972 SOLC

Coin: [[SOLC-19ed670f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/73=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $41,186 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/73=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.601%, max drawdown -7.33%, 30m change -7.33%, first touch neither, hypothetical exit F6_TIME -9.165% → LOSS
