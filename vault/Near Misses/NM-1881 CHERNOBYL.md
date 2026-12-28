---
near_miss: "NM-1881"
symbol: "CHERNOBYL"
contract: "0xbe48B1CdBa5552941Bdc9eCcb4E7c26f54cBcE62"
detected_at: "2026-12-18T15:33:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/63=1.05 (need >=2)"
margin_diff: -0.952
margin_diff_pct: -47.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.439
max_drawdown_pct: 0.0
chg_30m_pct: 58.943
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.801
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1881 CHERNOBYL

Coin: [[CHERNOBYL-be48ce62]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/63=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+300), 1h +118% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $33,324 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/63=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 62.439%, max drawdown 0.0%, 30m change 58.943%, first touch TP, hypothetical exit TP 33.801% → WIN
