---
near_miss: "NM-3291"
symbol: "Pilly"
contract: "0x3AC23563Ae79616EF8f7E687654CffF88620b944"
detected_at: "2026-12-21T21:56:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/58=1.29 (need >=2)"
margin_diff: -0.707
margin_diff_pct: -35.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.807
max_drawdown_pct: -19.639
chg_30m_pct: 1.807
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.23
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3291 Pilly

Coin: [[Pilly-3ac2b944]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/58=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $39,365 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/58=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.807%, max drawdown -19.639%, 30m change 1.807%, first touch SL, hypothetical exit STOP -21.23% → LOSS
