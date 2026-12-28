---
near_miss: "NM-2183"
symbol: "WHOSRIGHT"
contract: "0xAdFD67cD7d3B3A887573511299EeDc150f3B5A5F"
detected_at: "2026-12-19T06:27:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/58=1.07 (need >=2)"
margin_diff: -0.931
margin_diff_pct: -46.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.346
max_drawdown_pct: 0.0
chg_30m_pct: 1.346
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.661
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2183 WHOSRIGHT

Coin: [[WHOSRIGHT-adfd5a5f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/58=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,537 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/58=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.346%, max drawdown 0.0%, 30m change 1.346%, first touch neither, hypothetical exit F6_TIME -0.661% → LOSS
