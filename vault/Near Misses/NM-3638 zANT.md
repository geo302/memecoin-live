---
near_miss: "NM-3638"
symbol: "zANT"
contract: "0x2D60441bE199c49eDd5b50B1Da49AD801A69FB90"
detected_at: "2026-12-22T19:12:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/57=1.32 (need >=2)"
margin_diff: -0.684
margin_diff_pct: -34.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.272
max_drawdown_pct: 0.0
chg_30m_pct: 21.598
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.574
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3638 zANT

Coin: [[zANT-2d60fb90]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/57=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,563 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/57=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.272%, max drawdown 0.0%, 30m change 21.598%, first touch TP, hypothetical exit TP 33.574% → WIN
