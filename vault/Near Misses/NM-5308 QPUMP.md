---
near_miss: "NM-5308"
symbol: "QPUMP"
contract: "0x5be951d24ae5A6300717fC5Adffb29eAa69CB834"
detected_at: "2026-12-26T21:49:23-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.181
margin_diff_pct: -22.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.206
max_drawdown_pct: 0.0
chg_30m_pct: 67.206
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 61.178
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5308 QPUMP

Coin: [[QPUMP-5be9b834]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +119% (need +50..+300), 1h +119% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $35,107 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 71/31=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 24.0%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 67.206%, max drawdown 0.0%, 30m change 67.206%, first touch TP, hypothetical exit TP 61.178% → WIN
