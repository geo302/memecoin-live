---
near_miss: "NM-4606"
symbol: "HELP"
contract: "0xB0C25C286D21F5E345a454d43dF6d15c7CEbfC64"
detected_at: "2026-12-25T04:49:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/62=1.05 (need >=2)"
margin_diff: -0.952
margin_diff_pct: -47.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.625
max_drawdown_pct: 0.0
chg_30m_pct: 32.625
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.336
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4606 HELP

Coin: [[HELP-b0c2fc64]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/62=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $41,981 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/62=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.625%, max drawdown 0.0%, 30m change 32.625%, first touch TP, hypothetical exit TP 20.336% → WIN
