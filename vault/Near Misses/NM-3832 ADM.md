---
near_miss: "NM-3832"
symbol: "ADM"
contract: "0x82fa4FB40a08085A24C71a656b771779eEB01174"
detected_at: "2026-12-23T07:16:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/57=1.26 (need >=2)"
margin_diff: -0.737
margin_diff_pct: -36.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.766
max_drawdown_pct: 0.0
chg_30m_pct: 17.62
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.291
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3832 ADM

Coin: [[ADM-82fa1174]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/57=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,553 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/57=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.766%, max drawdown 0.0%, 30m change 17.62%, first touch neither, hypothetical exit TIME_30M 15.291% → WIN
