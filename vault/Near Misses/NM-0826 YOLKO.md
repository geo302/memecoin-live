---
near_miss: "NM-0826"
symbol: "YOLKO"
contract: "0xEE11CD2B5e41b3ECDf9E507Fb8E495236C9819d9"
detected_at: "2026-12-15T13:28:52-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.29 (need >=0.82)"
margin_diff: -0.532
margin_diff_pct: -64.88
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 112.599
max_drawdown_pct: -24.943
chg_30m_pct: -24.943
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.965
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0826 YOLKO

Coin: [[YOLKO-ee1119d9]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.29 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +95.61% (need +50..+300), 1h +285% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.29 (need >=0.82)
- [[Rule F3]] PASS: liq $26,454 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 94/9=10.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 112.599%, max drawdown -24.943%, 30m change -24.943%, first touch TP, hypothetical exit TP 47.965% → WIN
