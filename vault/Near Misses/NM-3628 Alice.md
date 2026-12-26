---
near_miss: "NM-3628"
symbol: "Alice"
contract: "0xE7F4C410856AF0D472b9e25Dd028DFFb5ae35D6e"
detected_at: "2026-12-22T18:35:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/61=1.31 (need >=2)"
margin_diff: -0.689
margin_diff_pct: -34.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.814
max_drawdown_pct: 0.0
chg_30m_pct: 19.814
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.442
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3628 Alice

Coin: [[Alice-e7f45d6e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/61=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $38,800 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/61=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.814%, max drawdown 0.0%, 30m change 19.814%, first touch neither, hypothetical exit TIME_30M 17.442% → WIN
