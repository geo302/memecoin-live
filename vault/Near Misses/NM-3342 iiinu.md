---
near_miss: "NM-3342"
symbol: "iiinu"
contract: "0xBd38Dd63090e676C88C4B12C8E5E48b3057079d8"
detected_at: "2026-12-22T00:51:53-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.51 (need >=0.82)"
margin_diff: -0.307
margin_diff_pct: -37.44
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 154.088
max_drawdown_pct: 0.0
chg_30m_pct: 152.399
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.632
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3342 iiinu

Coin: [[iiinu-bd3879d8]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.51 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.51 (need >=0.82)
- [[Rule F3]] PASS: liq $29,815 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 102/35=2.91 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 154.088%, max drawdown 0.0%, 30m change 152.399%, first touch TP, hypothetical exit TP 34.632% → WIN
