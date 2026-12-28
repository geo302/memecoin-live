---
near_miss: "NM-1468"
symbol: "BONKSHOT"
contract: "0x492492E3d88fEc33c6694e35e0Ea02B0123C66F1"
detected_at: "2026-12-17T13:34:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/74=0.99 (need >=2)"
margin_diff: -1.014
margin_diff_pct: -50.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.189
max_drawdown_pct: 0.0
chg_30m_pct: 20.189
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.809
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1468 BONKSHOT

Coin: [[BONKSHOT-492466f1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/74=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +127% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $33,719 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/74=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.189%, max drawdown 0.0%, 30m change 20.189%, first touch neither, hypothetical exit TIME_30M 17.809% → WIN
