---
near_miss: "NM-2428"
symbol: "OSTR"
contract: "0x22b9Ca4BDF72C3972F113A0e8b7e6d70Aa030983"
detected_at: "2026-12-19T18:40:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/75=1.05 (need >=2)"
margin_diff: -0.947
margin_diff_pct: -47.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.963
max_drawdown_pct: -13.234
chg_30m_pct: -13.234
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.683
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2428 OSTR

Coin: [[OSTR-22b90983]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/75=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $41,399 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/75=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.963%, max drawdown -13.234%, 30m change -13.234%, first touch SL, hypothetical exit STOP -14.683% → LOSS
