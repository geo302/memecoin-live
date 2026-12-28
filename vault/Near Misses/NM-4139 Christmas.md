---
near_miss: "NM-4139"
symbol: "Christmas"
contract: "0x0E3E66295515036c1d94A82021299832dF86d65D"
detected_at: "2026-12-24T02:23:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/72=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.116
max_drawdown_pct: 0.0
chg_30m_pct: 25.116
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.638
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4139 Christmas

Coin: [[Christmas-0e3ed65d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/72=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $40,096 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/72=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.116%, max drawdown 0.0%, 30m change 25.116%, first touch TP, hypothetical exit TP 22.638% → WIN
