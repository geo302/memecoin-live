---
near_miss: "NM-3980"
symbol: "GPRO"
contract: "0x8c297A686B85BC5Cdd006c1e6ACf3Dd8ea365Ed5"
detected_at: "2026-12-23T16:51:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/48=1.38 (need >=2)"
margin_diff: -0.625
margin_diff_pct: -31.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.567
max_drawdown_pct: -2.398
chg_30m_pct: 13.567
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.318
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3980 GPRO

Coin: [[GPRO-8c295ed5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/48=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $39,523 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/48=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 13.567%, max drawdown -2.398%, 30m change 13.567%, first touch neither, hypothetical exit TIME_30M 11.318% → WIN
