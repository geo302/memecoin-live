---
near_miss: "NM-0885"
symbol: "DMR"
contract: "0xDAF6C34F74832B05b714E672A4Be06C1028fE9d7"
detected_at: "2026-12-15T18:36:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/69=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.404
max_drawdown_pct: 0.0
chg_30m_pct: 29.404
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.841
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0885 DMR

Coin: [[DMR-daf6e9d7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/69=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $34,402 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/69=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.404%, max drawdown 0.0%, 30m change 29.404%, first touch TP, hypothetical exit TP 26.841% → WIN
