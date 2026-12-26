---
near_miss: "NM-3762"
symbol: "⏹️"
contract: "0xfEFCea1637dd88815ee94e121C4C72270F60ca25"
detected_at: "2026-12-23T02:40:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/66=1.03 (need >=2)"
margin_diff: -0.97
margin_diff_pct: -48.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.749
max_drawdown_pct: 0.0
chg_30m_pct: 7.388
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.262
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3762 coin

Coin: [[coin-fefcca25]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/66=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $37,625 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/66=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.749%, max drawdown 0.0%, 30m change 7.388%, first touch neither, hypothetical exit F6_TIME 5.262% → WIN
