---
near_miss: "NM-3116"
symbol: "ODDKIN"
contract: "0xca815b6fb549290a446eeC3ee25801B93415078F"
detected_at: "2026-12-21T10:30:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.34 (need >=0.82)"
margin_diff: -0.484
margin_diff_pct: -59.02
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 602.385
max_drawdown_pct: 0.0
chg_30m_pct: 516.534
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.667
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3116 ODDKIN

Coin: [[ODDKIN-ca81078f]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.34 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.34 (need >=0.82)
- [[Rule F3]] PASS: liq $28,424 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/6=4.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 602.385%, max drawdown 0.0%, 30m change 516.534%, first touch TP, hypothetical exit TP 36.667% → WIN
