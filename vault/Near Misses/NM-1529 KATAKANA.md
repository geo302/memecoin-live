---
near_miss: "NM-1529"
symbol: "KATAKANA"
contract: "0xb290FADaCD55BEf383e1576feF95C7330762BdFD"
detected_at: "2026-12-17T17:02:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/69=1.13 (need >=2)"
margin_diff: -0.87
margin_diff_pct: -43.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.576
max_drawdown_pct: 0.0
chg_30m_pct: 2.72
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.686
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1529 KATAKANA

Coin: [[KATAKANA-b290bdfd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/69=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,584 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/69=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.576%, max drawdown 0.0%, 30m change 2.72%, first touch neither, hypothetical exit F6_TIME 0.686% → WIN
