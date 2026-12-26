---
near_miss: "NM-3389"
symbol: "RYOSHI"
contract: "0x2B52f26ed52C9D6F8DaED1524b4F11E6356f5868"
detected_at: "2026-12-22T03:40:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/54=1.30 (need >=2)"
margin_diff: -0.704
margin_diff_pct: -35.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.519
max_drawdown_pct: 0.0
chg_30m_pct: 14.589
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.319
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3389 RYOSHI

Coin: [[RYOSHI-2b525868]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/54=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,625 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/54=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.519%, max drawdown 0.0%, 30m change 14.589%, first touch neither, hypothetical exit TIME_30M 12.319% → WIN
