---
near_miss: "NM-1725"
symbol: "Candle"
contract: "0x8Cc76274238FD070A21Da55d80f873ff00c13C79"
detected_at: "2026-12-18T07:12:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/52=1.21 (need >=2)"
margin_diff: -0.788
margin_diff_pct: -39.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.673
max_drawdown_pct: 0.0
chg_30m_pct: 27.19
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.744
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1725 Candle

Coin: [[Candle-8cc73c79]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/52=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $33,708 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/52=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.673%, max drawdown 0.0%, 30m change 27.19%, first touch TP, hypothetical exit TP 19.744% → WIN
