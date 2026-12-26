---
near_miss: "NM-0738"
symbol: "Obee"
contract: "0x9c5BDe2F0D81637A3Ae33da0603381b738187da9"
detected_at: "2026-12-15T06:20:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/68=1.21 (need >=2)"
margin_diff: -0.794
margin_diff_pct: -39.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.742
max_drawdown_pct: -5.427
chg_30m_pct: 1.592
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.42
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0738 Obee

Coin: [[Obee-9c5b7da9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/68=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $33,940 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/68=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.742%, max drawdown -5.427%, 30m change 1.592%, first touch neither, hypothetical exit F6_TIME -0.42% → LOSS
