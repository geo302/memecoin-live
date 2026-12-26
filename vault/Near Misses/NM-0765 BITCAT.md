---
near_miss: "NM-0765"
symbol: "BITCAT"
contract: "0x7dca62AA1F0908F4Fc4b5DffA2aa248A66621bb1"
detected_at: "2026-12-15T08:50:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 104/91=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.203
max_drawdown_pct: 0.0
chg_30m_pct: 7.203
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.08
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0765 BITCAT

Coin: [[BITCAT-7dca1bb1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 104/91=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $33,122 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 104/91=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.203%, max drawdown 0.0%, 30m change 7.203%, first touch neither, hypothetical exit F6_TIME 5.08% → WIN
