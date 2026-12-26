---
near_miss: "NM-4597"
symbol: "HELP"
contract: "0x64574CCC14E6b20708a04e0De7b9aea370F297b0"
detected_at: "2026-12-25T04:15:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/57=1.19 (need >=2)"
margin_diff: -0.807
margin_diff_pct: -40.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.089
max_drawdown_pct: 0.0
chg_30m_pct: 26.089
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.593
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4597 HELP

Coin: [[HELP-645797b0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/57=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $41,130 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/57=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.089%, max drawdown 0.0%, 30m change 26.089%, first touch TP, hypothetical exit TP 23.593% → WIN
