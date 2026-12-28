---
near_miss: "NM-5043"
symbol: "Freenet"
contract: "0xf3a37046D747fAC4FB07185e9D843587A6727323"
detected_at: "2026-12-26T06:50:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/67=1.34 (need >=2)"
margin_diff: -0.657
margin_diff_pct: -32.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.368
max_drawdown_pct: 0.0
chg_30m_pct: 20.061
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.684
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5043 Freenet

Coin: [[Freenet-f3a37323]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/67=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $43,010 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/67=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.368%, max drawdown 0.0%, 30m change 20.061%, first touch neither, hypothetical exit TIME_30M 17.684% → WIN
