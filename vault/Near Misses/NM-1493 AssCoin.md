---
near_miss: "NM-1493"
symbol: "AssCoin"
contract: "0xc7F4C22acC4c37D7804688eCAE3dA55D3ac574bE"
detected_at: "2026-12-17T15:03:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/58=1.16 (need >=2)"
margin_diff: -0.845
margin_diff_pct: -42.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.552
max_drawdown_pct: -1.951
chg_30m_pct: 7.552
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.422
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1493 AssCoin

Coin: [[AssCoin-c7f474be]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/58=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $37,745 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/58=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.552%, max drawdown -1.951%, 30m change 7.552%, first touch neither, hypothetical exit F6_TIME 5.422% → WIN
