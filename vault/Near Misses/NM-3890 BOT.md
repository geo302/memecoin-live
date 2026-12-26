---
near_miss: "NM-3890"
symbol: "BOT"
contract: "0x9CC1344b4fD1602F173b3F54E362fc8C0F5A9C7A"
detected_at: "2026-12-23T10:51:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/42=1.31 (need >=2)"
margin_diff: -0.69
margin_diff_pct: -34.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.528
max_drawdown_pct: 0.0
chg_30m_pct: 51.528
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.73
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3890 BOT

Coin: [[BOT-9cc19c7a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/42=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $33,015 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/42=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.528%, max drawdown 0.0%, 30m change 51.528%, first touch TP, hypothetical exit TP 24.73% → WIN
