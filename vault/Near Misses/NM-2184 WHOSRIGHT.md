---
near_miss: "NM-2184"
symbol: "WHOSRIGHT"
contract: "0xC44b2e78F997990Cc5B69fFa0678082D41d8c337"
detected_at: "2026-12-19T06:30:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/82=1.02 (need >=2)"
margin_diff: -0.976
margin_diff_pct: -48.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.453
max_drawdown_pct: 0.0
chg_30m_pct: 18.453
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.108
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2184 WHOSRIGHT

Coin: [[WHOSRIGHT-c44bc337]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/82=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $37,314 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/82=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.453%, max drawdown 0.0%, 30m change 18.453%, first touch neither, hypothetical exit TIME_30M 16.108% → WIN
