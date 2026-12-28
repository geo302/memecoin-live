---
near_miss: "NM-2267"
symbol: "Banthropic"
contract: "0x7f2a652fA0f2Eb46e4a74ece336dF9c1dd1cFcd7"
detected_at: "2026-12-19T10:07:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/64=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.924
max_drawdown_pct: 0.0
chg_30m_pct: 2.924
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.886
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2267 Banthropic

Coin: [[Banthropic-7f2afcd7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/64=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $40,094 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/64=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.924%, max drawdown 0.0%, 30m change 2.924%, first touch neither, hypothetical exit F6_TIME 0.886% → WIN
