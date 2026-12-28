---
near_miss: "NM-4205"
symbol: "PAIR"
contract: "0xa120914Fc4779f53e5e13faa7d84923a78d7C709"
detected_at: "2026-12-24T05:40:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/80=1.04 (need >=2)"
margin_diff: -0.962
margin_diff_pct: -48.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.467
max_drawdown_pct: 0.0
chg_30m_pct: 14.467
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.2
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4205 PAIR

Coin: [[PAIR-a120c709]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/80=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $40,485 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/80=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.467%, max drawdown 0.0%, 30m change 14.467%, first touch neither, hypothetical exit TIME_30M 12.2% → WIN
