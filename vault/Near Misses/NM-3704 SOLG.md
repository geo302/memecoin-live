---
near_miss: "NM-3704"
symbol: "SOLG"
contract: "0x7783A06B77D265CEAcB4f764A466A515f4Ada027"
detected_at: "2026-12-22T23:06:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/68=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.003
max_drawdown_pct: 0.0
chg_30m_pct: 34.003
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.349
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3704 SOLG

Coin: [[SOLG-7783a027]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/68=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $38,152 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/68=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.003%, max drawdown 0.0%, 30m change 34.003%, first touch TP, hypothetical exit TP 31.349% → WIN
