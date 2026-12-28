---
near_miss: "NM-1785"
symbol: "MULTIPOOL"
contract: "0x0B729a3852F02B91604bD5C77c3d52169fdfCF92"
detected_at: "2026-12-18T10:49:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/68=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.862
max_drawdown_pct: -0.19
chg_30m_pct: 20.862
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.469
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1785 MULTIPOOL

Coin: [[MULTIPOOL-0b72cf92]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/68=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $37,498 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/68=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.862%, max drawdown -0.19%, 30m change 20.862%, first touch neither, hypothetical exit TIME_30M 18.469% → WIN
