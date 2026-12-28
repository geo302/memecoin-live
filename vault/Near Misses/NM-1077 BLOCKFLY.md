---
near_miss: "NM-1077"
symbol: "BLOCKFLY"
contract: "0x019F8F2e807A6c6456d1D7cF1219Be7E874e693e"
detected_at: "2026-12-16T10:10:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/72=1.06 (need >=2)"
margin_diff: -0.944
margin_diff_pct: -47.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.453
max_drawdown_pct: -8.243
chg_30m_pct: 13.453
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.206
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1077 BLOCKFLY

Coin: [[BLOCKFLY-019f693e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/72=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $32,093 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/72=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.453%, max drawdown -8.243%, 30m change 13.453%, first touch neither, hypothetical exit TIME_30M 11.206% → WIN
