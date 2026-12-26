---
near_miss: "NM-3528"
symbol: "Grinch"
contract: "0x3dFd8d41fEdE58F2da0b75903629E40512F2d8b6"
detected_at: "2026-12-22T12:04:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/69=1.04 (need >=2)"
margin_diff: -0.957
margin_diff_pct: -47.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.56
max_drawdown_pct: 0.0
chg_30m_pct: 19.56
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.192
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3528 Grinch

Coin: [[Grinch-3dfdd8b6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/69=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $36,940 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/69=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.56%, max drawdown 0.0%, 30m change 19.56%, first touch neither, hypothetical exit TIME_30M 17.192% → WIN
