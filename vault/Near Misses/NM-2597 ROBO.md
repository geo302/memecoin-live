---
near_miss: "NM-2597"
symbol: "ROBO"
contract: "0x59c200F1aAC910a079022b99aEA0E3f08df9c1fe"
detected_at: "2026-12-20T03:20:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/78=1.21 (need >=2)"
margin_diff: -0.795
margin_diff_pct: -39.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.607
max_drawdown_pct: 0.0
chg_30m_pct: 13.607
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.357
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2597 ROBO

Coin: [[ROBO-59c2c1fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/78=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $41,550 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/78=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.607%, max drawdown 0.0%, 30m change 13.607%, first touch neither, hypothetical exit TIME_30M 11.357% → WIN
