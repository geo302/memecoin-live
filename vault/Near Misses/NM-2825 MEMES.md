---
near_miss: "NM-2825"
symbol: "MEMES"
contract: "0x55F3e7635306E554Af701c3474d8170929D1eE18"
detected_at: "2026-12-20T14:46:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 146/113=1.29 (need >=2)"
margin_diff: -0.708
margin_diff_pct: -35.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.162
max_drawdown_pct: 0.0
chg_30m_pct: 16.162
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.861
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2825 MEMES

Coin: [[MEMES-55f3ee18]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 146/113=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +93.12% (need +50..+300), 1h +868% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.12 (need >=0.82)
- [[Rule F3]] PASS: liq $31,394 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 146/113=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.162%, max drawdown 0.0%, 30m change 16.162%, first touch neither, hypothetical exit TIME_30M 13.861% → WIN
