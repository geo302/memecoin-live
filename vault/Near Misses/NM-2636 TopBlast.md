---
near_miss: "NM-2636"
symbol: "TopBlast"
contract: "0x1761E43d73d4f710065d430CD9308dF0966F1457"
detected_at: "2026-12-20T05:37:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/62=1.18 (need >=2)"
margin_diff: -0.823
margin_diff_pct: -41.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.365
max_drawdown_pct: 0.0
chg_30m_pct: 18.365
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.021
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2636 TopBlast

Coin: [[TopBlast-17611457]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/62=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,704 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/62=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.365%, max drawdown 0.0%, 30m change 18.365%, first touch neither, hypothetical exit TIME_30M 16.021% → WIN
