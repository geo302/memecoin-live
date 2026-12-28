---
near_miss: "NM-0702"
symbol: "CLAWDE"
contract: "0xB9A29AeC22CDaceC3502887FE0eec391ffa37b07"
detected_at: "2026-12-14T04:40:13-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.38 (need >=0.82)"
margin_diff: -0.44
margin_diff_pct: -53.66
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 112.923
max_drawdown_pct: 0.0
chg_30m_pct: 99.598
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.908
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0702 CLAWDE

Coin: [[CLAWDE-b9a27b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.38 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +103% (need +50..+300), 1h +103% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.38 (need >=0.82)
- [[Rule F3]] PASS: liq $27,182 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 31/14=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 112.923%, max drawdown 0.0%, 30m change 99.598%, first touch TP, hypothetical exit TP 19.908% → WIN
