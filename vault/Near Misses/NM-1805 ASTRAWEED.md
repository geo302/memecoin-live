---
near_miss: "NM-1805"
symbol: "ASTRAWEED"
contract: "0x5727F9052784b9104c4C8b460e3323Fb6b404460"
detected_at: "2026-12-18T12:02:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/56=1.66 (need >=2)"
margin_diff: -0.339
margin_diff_pct: -16.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.115
max_drawdown_pct: -4.229
chg_30m_pct: 2.115
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.092
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1805 ASTRAWEED

Coin: [[ASTRAWEED-57274460]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/56=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +615% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] PASS: liq $26,125 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/56=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.115%, max drawdown -4.229%, 30m change 2.115%, first touch neither, hypothetical exit F6_TIME 0.092% → WIN
