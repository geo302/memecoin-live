---
near_miss: "NM-0543"
symbol: "AMM"
contract: "0xf375519B5f253F1fa992d5658171cB69DcDb0E5B"
detected_at: "2026-12-12T22:17:23-05:00"
failed_check: "F1"
failed_detail: "5m +350% (need +50..+300), 1h +350% (need <= +3500)"
margin_diff: 50.0
margin_diff_pct: 16.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.798
max_drawdown_pct: 0.0
chg_30m_pct: 8.952
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 6.794
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0543 AMM

Coin: [[AMM-f3750e5b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +350% (need +50..+300), 1h +350% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +350% (need +50..+300), 1h +350% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $20,300 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/27=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.798%, max drawdown 0.0%, 30m change 8.952%, first touch neither, hypothetical exit TIME_30M 6.794% → WIN
