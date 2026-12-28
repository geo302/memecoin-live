---
near_miss: "NM-4188"
symbol: "ZECT"
contract: "0x6e5a0D04a61A5433b4c0773f2DfF2BAe4D4559d3"
detected_at: "2026-12-24T04:39:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/49=1.31 (need >=2)"
margin_diff: -0.694
margin_diff_pct: -34.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.424
max_drawdown_pct: -7.296
chg_30m_pct: 21.424
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.02
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4188 ZECT

Coin: [[ZECT-6e5a59d3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/49=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $40,387 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/49=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.424%, max drawdown -7.296%, 30m change 21.424%, first touch TP, hypothetical exit TP 19.02% → WIN
