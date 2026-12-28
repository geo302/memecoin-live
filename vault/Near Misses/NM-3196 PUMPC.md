---
near_miss: "NM-3196"
symbol: "PUMPC"
contract: "0x05B871C5fB12ED2450267f48264A362e77DF2eAa"
detected_at: "2026-12-21T15:30:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/65=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.034
max_drawdown_pct: -2.505
chg_30m_pct: 12.034
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.816
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3196 PUMPC

Coin: [[PUMPC-05b82eaa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/65=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,973 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/65=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.034%, max drawdown -2.505%, 30m change 12.034%, first touch neither, hypothetical exit TIME_30M 9.816% → WIN
