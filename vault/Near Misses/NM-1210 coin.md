---
near_miss: "NM-1210"
symbol: "***"
contract: "0x2E79B0192852fda1b476BF461fA147F03146520e"
detected_at: "2026-12-16T20:46:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/73=1.03 (need >=2)"
margin_diff: -0.973
margin_diff_pct: -48.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.539
max_drawdown_pct: -1.656
chg_30m_pct: 12.539
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.311
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1210 coin

Coin: [[coin-2e79520e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/73=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $32,626 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/73=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.539%, max drawdown -1.656%, 30m change 12.539%, first touch neither, hypothetical exit TIME_30M 10.311% → WIN
