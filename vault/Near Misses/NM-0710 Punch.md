---
near_miss: "NM-0710"
symbol: "Punch"
contract: "0x343c00467996369306f1d3100947e5c5903b6a23"
detected_at: "2026-12-14T09:22:52-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.68 (need >=0.82)"
margin_diff: -0.139
margin_diff_pct: -16.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 66.345
max_drawdown_pct: 0.0
chg_30m_pct: 53.963
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.25
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0710 Punch

Coin: [[Punch-343c6a23]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.68 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +427% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.68 (need >=0.82)
- [[Rule F3]] PASS: liq $32,537 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 222/35=6.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 66.345%, max drawdown 0.0%, 30m change 53.963%, first touch TP, hypothetical exit TP 31.25% → WIN
