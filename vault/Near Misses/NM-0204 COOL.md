---
near_miss: "NM-0204"
symbol: "COOL"
contract: "0x94c3EEd6284b76aeE14BBd76B7e64720a5408301"
detected_at: "2026-12-07T16:06:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 706/624=1.13 (need >=2)"
margin_diff: -0.869
margin_diff_pct: -43.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.506
max_drawdown_pct: -87.867
chg_30m_pct: -87.709
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.188
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0204 COOL

Coin: [[COOL-94c38301]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 706/624=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +54.49% (need +50..+300), 1h +1047% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.78 (need >=0.82)
- [[Rule F3]] PASS: liq $25,375 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 706/624=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 0.506%, max drawdown -87.867%, 30m change -87.709%, first touch SL, hypothetical exit STOP -12.188% → LOSS
