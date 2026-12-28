---
near_miss: "NM-1510"
symbol: "AssCoin"
contract: "0x5DF9E4473fa712D478cD2C306A4C2db494C58645"
detected_at: "2026-12-17T16:07:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/75=1.19 (need >=2)"
margin_diff: -0.813
margin_diff_pct: -40.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.761
max_drawdown_pct: 0.0
chg_30m_pct: 5.761
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.667
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1510 AssCoin

Coin: [[AssCoin-5df98645]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/75=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $39,088 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/75=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.761%, max drawdown 0.0%, 30m change 5.761%, first touch neither, hypothetical exit F6_TIME 3.667% → WIN
