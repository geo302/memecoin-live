---
near_miss: "NM-2285"
symbol: "Banthropic"
contract: "0x287D972bf7f26b3B94Ed85ADd926996F13d6Ddcf"
detected_at: "2026-12-19T10:53:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/62=1.26 (need >=2)"
margin_diff: -0.742
margin_diff_pct: -37.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.206
max_drawdown_pct: 0.0
chg_30m_pct: 35.206
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.528
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2285 Banthropic

Coin: [[Banthropic-287dddcf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/62=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $37,968 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/62=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.206%, max drawdown 0.0%, 30m change 35.206%, first touch TP, hypothetical exit TP 32.528% → WIN
