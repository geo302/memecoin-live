---
near_miss: "NM-1832"
symbol: "WALTER"
contract: "0x6A4644688b85dc1AC54F99f1221E5c7213EFfd94"
detected_at: "2026-12-18T13:15:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/53=1.70 (need >=2)"
margin_diff: -0.302
margin_diff_pct: -15.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.123
max_drawdown_pct: 0.0
chg_30m_pct: 12.069
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.85
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1832 WALTER

Coin: [[WALTER-6a46fd94]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/53=1.70 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +560% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.61 (need >=0.82)
- [[Rule F3]] PASS: liq $25,097 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/53=1.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.123%, max drawdown 0.0%, 30m change 12.069%, first touch neither, hypothetical exit TIME_30M 9.85% → WIN
