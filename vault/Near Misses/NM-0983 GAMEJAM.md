---
near_miss: "NM-0983"
symbol: "GAMEJAM"
contract: "0x1859949B53341Db9Ec998930e6fa59Ad72495826"
detected_at: "2026-12-16T02:17:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/68=1.16 (need >=2)"
margin_diff: -0.838
margin_diff_pct: -41.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.261
max_drawdown_pct: -4.27
chg_30m_pct: 14.261
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.999
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0983 GAMEJAM

Coin: [[GAMEJAM-18595826]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/68=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $31,260 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/68=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.261%, max drawdown -4.27%, 30m change 14.261%, first touch neither, hypothetical exit TIME_30M 11.999% → WIN
