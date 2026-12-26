---
near_miss: "NM-2495"
symbol: "INSTAR"
contract: "0x32e342e0c4335B470Ca8feA49a369b317F1f3096"
detected_at: "2026-12-19T22:07:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 118/94=1.26 (need >=2)"
margin_diff: -0.745
margin_diff_pct: -37.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.617
max_drawdown_pct: 0.0
chg_30m_pct: 2.617
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.585
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2495 INSTAR

Coin: [[INSTAR-32e33096]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 118/94=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +977% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.08 (need >=0.82)
- [[Rule F3]] PASS: liq $32,962 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 118/94=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.617%, max drawdown 0.0%, 30m change 2.617%, first touch neither, hypothetical exit F6_TIME 0.585% → WIN
