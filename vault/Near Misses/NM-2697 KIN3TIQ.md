---
near_miss: "NM-2697"
symbol: "KIN3TIQ"
contract: "0x4687BAb09785aA297bD87172A064970aE9F72f5B"
detected_at: "2026-12-20T09:00:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/73=1.01 (need >=2)"
margin_diff: -0.986
margin_diff_pct: -49.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.076
max_drawdown_pct: 0.0
chg_30m_pct: 39.076
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.322
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2697 KIN3TIQ

Coin: [[KIN3TIQ-46872f5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/73=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $36,666 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/73=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.076%, max drawdown 0.0%, 30m change 39.076%, first touch TP, hypothetical exit TP 36.322% → WIN
