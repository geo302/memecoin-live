---
near_miss: "NM-0872"
symbol: "DMR"
contract: "0x2795626D7cCde7C9e3711AeEf80499c445baC722"
detected_at: "2026-12-15T17:30:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/68=1.15 (need >=2)"
margin_diff: -0.853
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.436
max_drawdown_pct: 0.0
chg_30m_pct: 26.436
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.693
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0872 DMR

Coin: [[DMR-2795c722]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/68=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $32,795 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/68=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.436%, max drawdown 0.0%, 30m change 26.436%, first touch TP, hypothetical exit TP 20.693% → WIN
