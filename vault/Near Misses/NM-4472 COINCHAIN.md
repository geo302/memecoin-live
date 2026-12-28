---
near_miss: "NM-4472"
symbol: "COINCHAIN"
contract: "0x76407f256152d7c8D3967C8E1b6326bE8558ab51"
detected_at: "2026-12-24T20:57:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/61=1.15 (need >=2)"
margin_diff: -0.852
margin_diff_pct: -42.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.02
max_drawdown_pct: 0.0
chg_30m_pct: 17.02
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.703
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4472 COINCHAIN

Coin: [[COINCHAIN-7640ab51]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/61=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $43,216 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/61=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.02%, max drawdown 0.0%, 30m change 17.02%, first touch neither, hypothetical exit TIME_30M 14.703% → WIN
