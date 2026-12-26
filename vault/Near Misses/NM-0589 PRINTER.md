---
near_miss: "NM-0589"
symbol: "PRINTER"
contract: "0xa0e2a1F80c5049539E6F9b0C8D218685ADab5A9d"
detected_at: "2026-12-13T05:55:37-05:00"
failed_check: "F1"
failed_detail: "5m +420% (need +50..+300), 1h +420% (need <= +3500)"
margin_diff: 120.0
margin_diff_pct: 40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.635
chg_30m_pct: -1.635
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.583
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0589 PRINTER

Coin: [[PRINTER-a0e25a9d]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +420% (need +50..+300), 1h +420% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +420% (need +50..+300), 1h +420% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $21,871 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/24=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.635%, 30m change -1.635%, first touch neither, hypothetical exit F6_TIME -3.583% → LOSS
