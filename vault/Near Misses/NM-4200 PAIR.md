---
near_miss: "NM-4200"
symbol: "PAIR"
contract: "0xC54009508c3C68ABBb15A8d774ffb98E9E009962"
detected_at: "2026-12-24T05:20:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/74=1.14 (need >=2)"
margin_diff: -0.865
margin_diff_pct: -43.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.899
chg_30m_pct: -9.899
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.684
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4200 PAIR

Coin: [[PAIR-c5409962]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/74=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +222% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $42,195 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/74=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.899%, 30m change -9.899%, first touch SL, hypothetical exit STOP -11.684% → LOSS
