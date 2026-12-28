---
near_miss: "NM-2574"
symbol: "POOP"
contract: "0xdFbee7E97b31e2dE96D322e05A8390834C2397dD"
detected_at: "2026-12-20T02:24:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/79=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.872
max_drawdown_pct: 0.0
chg_30m_pct: 12.872
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.637
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2574 POOP

Coin: [[POOP-dfbe97dd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/79=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +242% (need +50..+300), 1h +242% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $42,882 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/79=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.872%, max drawdown 0.0%, 30m change 12.872%, first touch neither, hypothetical exit TIME_30M 10.637% → WIN
