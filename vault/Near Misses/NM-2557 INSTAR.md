---
near_miss: "NM-2557"
symbol: "INSTAR"
contract: "0x9803C03C32a874d012bf3E38b7ec87D8d7F95712"
detected_at: "2026-12-20T01:23:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 128/103=1.24 (need >=2)"
margin_diff: -0.757
margin_diff_pct: -37.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.151
max_drawdown_pct: 0.0
chg_30m_pct: 10.151
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.97
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2557 INSTAR

Coin: [[INSTAR-98035712]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 128/103=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +954% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.63 (need >=0.82)
- [[Rule F3]] PASS: liq $32,811 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 128/103=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.151%, max drawdown 0.0%, 30m change 10.151%, first touch neither, hypothetical exit F6_TIME 7.97% → WIN
