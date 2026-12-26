---
near_miss: "NM-3814"
symbol: "BWORLD"
contract: "0x270af16e3EC3bb712B4011e5e77d77e8e357aef2"
detected_at: "2026-12-23T06:05:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/51=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.537
max_drawdown_pct: -12.655
chg_30m_pct: 25.537
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.385
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3814 BWORLD

Coin: [[BWORLD-270aaef2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/51=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $40,207 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/51=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.537%, max drawdown -12.655%, 30m change 25.537%, first touch SL, hypothetical exit STOP -14.385% → LOSS
