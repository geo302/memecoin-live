---
near_miss: "NM-0178"
symbol: "Wilbur"
contract: "0x057E00320308F955cF05081f0e71942e035a8777"
detected_at: "2026-12-06T06:53:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.197
margin_diff_pct: -24.02
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.347
max_drawdown_pct: 0.0
chg_30m_pct: 12.347
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.122
hypothetical_outcome: "WIN"
smart_wallet_count: 55
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0178 Wilbur

Coin: [[Wilbur-057e8777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +90.39% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $20,147 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 88/41=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.347%, max drawdown 0.0%, 30m change 12.347%, first touch neither, hypothetical exit TIME_30M 10.122% → WIN
