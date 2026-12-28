---
near_miss: "NM-1273"
symbol: "TOYS"
contract: "0xb61B1c623B17f31Aef53735185881123A1e05EDe"
detected_at: "2026-12-17T01:33:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/56=1.11 (need >=2)"
margin_diff: -0.893
margin_diff_pct: -44.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.84
max_drawdown_pct: -4.423
chg_30m_pct: 27.84
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.309
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1273 TOYS

Coin: [[TOYS-b61b5ede]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/56=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +119% (need +50..+300), 1h +119% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $31,216 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/56=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.84%, max drawdown -4.423%, 30m change 27.84%, first touch TP, hypothetical exit TP 25.309% → WIN
