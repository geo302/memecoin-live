---
near_miss: "NM-2979"
symbol: "OFFICENOUN"
contract: "0x54933A18a4cD35Ef1b62B7dd29009c25378f4366"
detected_at: "2026-12-21T00:07:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/66=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.61
max_drawdown_pct: 0.0
chg_30m_pct: 30.61
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.023
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2979 OFFICENOUN

Coin: [[OFFICENOUN-54934366]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/66=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $37,413 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/66=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.61%, max drawdown 0.0%, 30m change 30.61%, first touch TP, hypothetical exit TP 28.023% → WIN
