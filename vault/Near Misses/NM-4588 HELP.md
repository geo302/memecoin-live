---
near_miss: "NM-4588"
symbol: "HELP"
contract: "0x7620Cc9Af8960D27C690F93E0D9b33f609A3a70E"
detected_at: "2026-12-25T03:49:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 48/42=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.473
max_drawdown_pct: 0.0
chg_30m_pct: 43.7
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 50.434
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4588 HELP

Coin: [[HELP-7620a70e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 48/42=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $34,421 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 48/42=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.473%, max drawdown 0.0%, 30m change 43.7%, first touch TP, hypothetical exit TP 50.434% → WIN
