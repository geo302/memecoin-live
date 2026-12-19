---
near_miss: "NM-1135"
symbol: "BEANIE"
contract: "0x8eb5c612f26b8A2F96c2d77A32815D69817366C6"
detected_at: "2026-12-16T14:51:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/76=1.05 (need >=2)"
margin_diff: -0.947
margin_diff_pct: -47.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.567
max_drawdown_pct: 0.0
chg_30m_pct: 23.567
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.808
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1135 BEANIE

Coin: [[BEANIE-8eb566c6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/76=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $31,958 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/76=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 23.567%, max drawdown 0.0%, 30m change 23.567%, first touch TP, hypothetical exit TP 20.808% → WIN
