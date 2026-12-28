---
near_miss: "NM-1689"
symbol: "CatFi"
contract: "0xD89631fdC7321b537D62eA547f5239e5ba0C916A"
detected_at: "2026-12-18T04:34:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/69=1.04 (need >=2)"
margin_diff: -0.957
margin_diff_pct: -47.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.763
max_drawdown_pct: 0.0
chg_30m_pct: 7.057
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.937
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1689 CatFi

Coin: [[CatFi-d896916a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/69=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $34,953 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/69=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.763%, max drawdown 0.0%, 30m change 7.057%, first touch neither, hypothetical exit F6_TIME 4.937% → WIN
