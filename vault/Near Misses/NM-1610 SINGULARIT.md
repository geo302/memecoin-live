---
near_miss: "NM-1610"
symbol: "SINGULARIT"
contract: "0x9cDb27BF1372b0ad671c94D11939b63A3bD7b386"
detected_at: "2026-12-17T22:30:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/59=1.19 (need >=2)"
margin_diff: -0.814
margin_diff_pct: -40.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.75
max_drawdown_pct: 0.0
chg_30m_pct: 32.75
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.121
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1610 SINGULARIT

Coin: [[SINGULARIT-9cdbb386]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/59=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $34,974 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/59=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.75%, max drawdown 0.0%, 30m change 32.75%, first touch TP, hypothetical exit TP 30.121% → WIN
