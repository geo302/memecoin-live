---
near_miss: "NM-2470"
symbol: "Imagine"
contract: "0x355990F83632A0F5Ec287225e48F8379dd7170E9"
detected_at: "2026-12-19T20:47:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 121/95=1.27 (need >=2)"
margin_diff: -0.726
margin_diff_pct: -36.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.674
max_drawdown_pct: 0.0
chg_30m_pct: 6.674
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.562
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2470 Imagine

Coin: [[Imagine-355970e9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 121/95=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +952% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.78 (need >=0.82)
- [[Rule F3]] PASS: liq $32,994 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 121/95=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 6.674%, max drawdown 0.0%, 30m change 6.674%, first touch neither, hypothetical exit F6_TIME 4.562% → WIN
