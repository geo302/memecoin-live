---
near_miss: "NM-0549"
symbol: "GAIA"
contract: "0x1736CA1e96ffe3AdA02285C9F9212027F7e78Fed"
detected_at: "2026-12-12T23:05:42-05:00"
failed_check: "F1"
failed_detail: "5m +438% (need +50..+300), 1h +438% (need <= +3500)"
margin_diff: 138.0
margin_diff_pct: 46.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.106
max_drawdown_pct: 0.0
chg_30m_pct: 23.831
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.549
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0549 GAIA

Coin: [[GAIA-17368fed]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +438% (need +50..+300), 1h +438% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +438% (need +50..+300), 1h +438% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $22,189 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/28=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.106%, max drawdown 0.0%, 30m change 23.831%, first touch TP, hypothetical exit TP 26.549% → WIN
