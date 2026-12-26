---
near_miss: "NM-1478"
symbol: "AssCoin"
contract: "0x6680e7130E6257F64742AF5F9BC4603B02df2C6F"
detected_at: "2026-12-17T14:04:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/65=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.892
max_drawdown_pct: 0.0
chg_30m_pct: 3.431
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.383
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1478 AssCoin

Coin: [[AssCoin-66802c6f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/65=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $37,511 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/65=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.892%, max drawdown 0.0%, 30m change 3.431%, first touch neither, hypothetical exit F6_TIME 1.383% → WIN
