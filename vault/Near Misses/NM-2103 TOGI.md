---
near_miss: "NM-2103"
symbol: "TOGI"
contract: "0x97fB3080Fdd87ce098775B5C7F582562fDb7b590"
detected_at: "2026-12-19T02:46:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/76=1.63 (need >=2)"
margin_diff: -0.368
margin_diff_pct: -18.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.652
max_drawdown_pct: 0.0
chg_30m_pct: 1.652
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.361
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2103 TOGI

Coin: [[TOGI-97fbb590]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/76=1.63 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +813% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.84 (need >=0.82)
- [[Rule F3]] PASS: liq $30,839 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/76=1.63 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.652%, max drawdown 0.0%, 30m change 1.652%, first touch neither, hypothetical exit F6_TIME -0.361% → LOSS
