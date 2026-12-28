---
near_miss: "NM-2031"
symbol: "Santa"
contract: "0x65995107A378a627462302AAd79347086148E855"
detected_at: "2026-12-18T23:34:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/75=1.03 (need >=2)"
margin_diff: -0.973
margin_diff_pct: -48.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.771
max_drawdown_pct: -3.086
chg_30m_pct: 19.771
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.4
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2031 Santa

Coin: [[Santa-6599e855]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/75=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $40,500 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/75=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.771%, max drawdown -3.086%, 30m change 19.771%, first touch neither, hypothetical exit TIME_30M 17.4% → WIN
