---
near_miss: "NM-0750"
symbol: "BRIEFED"
contract: "0xbdA01fa0412a16d824933Ae45ec293b58951c707"
detected_at: "2026-12-15T07:17:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/84=1.06 (need >=2)"
margin_diff: -0.94
margin_diff_pct: -47.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.935
max_drawdown_pct: 0.0
chg_30m_pct: 2.935
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.896
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0750 BRIEFED

Coin: [[BRIEFED-bda0c707]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/84=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $33,764 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/84=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.935%, max drawdown 0.0%, 30m change 2.935%, first touch neither, hypothetical exit F6_TIME 0.896% → WIN
