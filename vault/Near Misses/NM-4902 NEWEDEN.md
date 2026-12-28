---
near_miss: "NM-4902"
symbol: "NEWEDEN"
contract: "0xDda61BaC2D5B5BA5c43230213f6360cCF89b2bA3"
detected_at: "2026-12-25T23:05:47-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.24 (need >=0.82)"
margin_diff: -0.579
margin_diff_pct: -70.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 119.515
max_drawdown_pct: 0.0
chg_30m_pct: 87.069
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.551
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4902 NEWEDEN

Coin: [[NEWEDEN-dda62ba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.24 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.24 (need >=0.82)
- [[Rule F3]] PASS: liq $29,224 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 43/3=14.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 119.515%, max drawdown 0.0%, 30m change 87.069%, first touch TP, hypothetical exit TP 23.551% → WIN
