---
near_miss: "NM-4463"
symbol: "pENGINE"
contract: "0x4E8B2479f0123Dc7E0F3b2cF28E168E60b335352"
detected_at: "2026-12-24T20:25:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/57=1.14 (need >=2)"
margin_diff: -0.86
margin_diff_pct: -43.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.771
max_drawdown_pct: 0.0
chg_30m_pct: 35.615
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.825
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4463 pENGINE

Coin: [[pENGINE-4e8b5352]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/57=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $37,635 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/57=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.771%, max drawdown 0.0%, 30m change 35.615%, first touch TP, hypothetical exit TP 45.825% → WIN
