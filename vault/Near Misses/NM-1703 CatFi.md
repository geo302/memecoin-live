---
near_miss: "NM-1703"
symbol: "CatFi"
contract: "0xe988aF83FE1f6d7d471F4ED0F8773697B95A626b"
detected_at: "2026-12-18T05:49:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/70=1.21 (need >=2)"
margin_diff: -0.786
margin_diff_pct: -39.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.448
max_drawdown_pct: 0.0
chg_30m_pct: 6.573
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.462
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1703 CatFi

Coin: [[CatFi-e988626b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/70=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $38,403 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/70=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.448%, max drawdown 0.0%, 30m change 6.573%, first touch neither, hypothetical exit F6_TIME 4.462% → WIN
