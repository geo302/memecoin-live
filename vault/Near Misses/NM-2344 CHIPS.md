---
near_miss: "NM-2344"
symbol: "CHIPS"
contract: "0x2B73C66f87ea085529Ba7464Aa55efC6a27809F3"
detected_at: "2026-12-19T14:20:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/78=1.14 (need >=2)"
margin_diff: -0.859
margin_diff_pct: -42.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.236
chg_30m_pct: -2.236
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.171
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2344 CHIPS

Coin: [[CHIPS-2b7309f3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/78=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $41,327 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/78=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.236%, 30m change -2.236%, first touch neither, hypothetical exit F6_TIME -4.171% → LOSS
