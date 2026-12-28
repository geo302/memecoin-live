---
near_miss: "NM-1884"
symbol: "nima"
contract: "0x8BB1F8B67122DACDC94fb4c50ea6079b019D973E"
detected_at: "2026-12-18T15:44:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/63=1.24 (need >=2)"
margin_diff: -0.762
margin_diff_pct: -38.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.678
max_drawdown_pct: 0.0
chg_30m_pct: 15.678
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.387
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1884 nima

Coin: [[nima-8bb1973e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/63=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,667 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/63=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.678%, max drawdown 0.0%, 30m change 15.678%, first touch neither, hypothetical exit TIME_30M 13.387% → WIN
