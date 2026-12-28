---
near_miss: "NM-0062"
symbol: "CEO"
contract: "0x50F9399d6B842725F6B32cAd23879293Ef1eA63a"
detected_at: "2026-11-28T15:03:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 979/702=1.39 (need >=2)"
margin_diff: -0.605
margin_diff_pct: -30.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 489.477
max_drawdown_pct: -23.039
chg_30m_pct: 460.399
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -24.563
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0062 CEO

Coin: [[CEO-50f9a63a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 979/702=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.59% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 13.30 (need >=0.82)
- [[Rule F3]] PASS: liq $30,913 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 979/702=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/?%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 489.477%, max drawdown -23.039%, 30m change 460.399%, first touch SL, hypothetical exit STOP -24.563% → LOSS
