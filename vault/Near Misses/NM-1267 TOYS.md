---
near_miss: "NM-1267"
symbol: "TOYS"
contract: "0x10474F95781aedb66B32118B8deBF8a6F857C091"
detected_at: "2026-12-17T01:04:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/73=1.18 (need >=2)"
margin_diff: -0.822
margin_diff_pct: -41.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.807
max_drawdown_pct: 0.0
chg_30m_pct: 34.807
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.138
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1267 TOYS

Coin: [[TOYS-1047c091]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/73=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $36,815 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/73=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.807%, max drawdown 0.0%, 30m change 34.807%, first touch TP, hypothetical exit TP 32.138% → WIN
