---
near_miss: "NM-3569"
symbol: "botbook"
contract: "0x7459413e006dc1F54f91eE3834602bB80f9C1a67"
detected_at: "2026-12-22T14:55:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/70=1.21 (need >=2)"
margin_diff: -0.786
margin_diff_pct: -39.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.129
max_drawdown_pct: 0.0
chg_30m_pct: 11.281
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.078
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3569 botbook

Coin: [[botbook-74591a67]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/70=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +229% (need +50..+300), 1h +229% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $40,444 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/70=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.129%, max drawdown 0.0%, 30m change 11.281%, first touch neither, hypothetical exit TIME_30M 9.078% → WIN
