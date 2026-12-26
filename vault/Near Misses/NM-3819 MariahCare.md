---
near_miss: "NM-3819"
symbol: "MariahCare"
contract: "0x9f1b19b6314f8E94582a03Ad7e924e340C113a86"
detected_at: "2026-12-23T06:30:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/53=1.25 (need >=2)"
margin_diff: -0.755
margin_diff_pct: -37.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.17
max_drawdown_pct: 0.0
chg_30m_pct: 38.17
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.161
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3819 MariahCare

Coin: [[MariahCare-9f1b3a86]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/53=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,371 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/53=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.17%, max drawdown 0.0%, 30m change 38.17%, first touch TP, hypothetical exit TP 19.161% → WIN
