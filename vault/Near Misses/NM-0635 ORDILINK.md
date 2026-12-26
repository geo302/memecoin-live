---
near_miss: "NM-0635"
symbol: "ORDILINK"
contract: "0x3564853b39f52C0512463c52206f8F372a893B69"
detected_at: "2026-12-13T12:46:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/52=1.69 (need >=2)"
margin_diff: -0.308
margin_diff_pct: -15.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.267
max_drawdown_pct: 0.0
chg_30m_pct: 2.267
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.241
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0635 ORDILINK

Coin: [[ORDILINK-35643b69]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/52=1.69 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +609% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.64 (need >=0.82)
- [[Rule F3]] PASS: liq $25,539 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/52=1.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 3.3%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 2.267%, max drawdown 0.0%, 30m change 2.267%, first touch neither, hypothetical exit F6_TIME 0.241% → WIN
