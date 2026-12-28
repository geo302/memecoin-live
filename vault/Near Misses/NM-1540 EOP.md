---
near_miss: "NM-1540"
symbol: "E/OP"
contract: "0xfD564eaac096D0D5b17d97C76D1B84bea3417292"
detected_at: "2026-12-17T17:46:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/81=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.651
max_drawdown_pct: 0.0
chg_30m_pct: 9.651
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.479
hypothetical_outcome: "WIN"
smart_wallet_count: 41
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1540 EOP

Coin: [[EOP-fd567292]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/81=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $37,393 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/81=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.651%, max drawdown 0.0%, 30m change 9.651%, first touch neither, hypothetical exit F6_TIME 7.479% → WIN
