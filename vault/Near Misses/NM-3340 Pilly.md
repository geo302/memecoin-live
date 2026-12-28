---
near_miss: "NM-3340"
symbol: "Pilly"
contract: "0x0eC10461193a9d1eED3680697f1B15cF27769f52"
detected_at: "2026-12-22T00:47:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/56=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.992
max_drawdown_pct: 0.0
chg_30m_pct: 1.195
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.809
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3340 Pilly

Coin: [[Pilly-0ec19f52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/56=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $36,440 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/56=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.992%, max drawdown 0.0%, 30m change 1.195%, first touch neither, hypothetical exit F6_TIME -0.809% → LOSS
