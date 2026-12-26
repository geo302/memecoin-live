---
near_miss: "NM-4190"
symbol: "ZECT"
contract: "0x74d59F538A2927fbf9df9f7D4954296DBa1A1Ce5"
detected_at: "2026-12-24T04:47:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/51=1.35 (need >=2)"
margin_diff: -0.647
margin_diff_pct: -32.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.409
max_drawdown_pct: 0.0
chg_30m_pct: 34.409
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.699
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4190 ZECT

Coin: [[ZECT-74d51ce5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/51=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +137% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $36,276 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/51=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.409%, max drawdown 0.0%, 30m change 34.409%, first touch TP, hypothetical exit TP 21.699% → WIN
