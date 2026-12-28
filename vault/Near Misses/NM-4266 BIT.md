---
near_miss: "NM-4266"
symbol: "BIT"
contract: "0xd286143Ee77d680Af2100c71BA1A34C95fd5119d"
detected_at: "2026-12-24T09:00:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/62=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.802
max_drawdown_pct: 0.0
chg_30m_pct: 45.655
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.816
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4266 BIT

Coin: [[BIT-d286119d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/62=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $37,564 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/62=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 50.802%, max drawdown 0.0%, 30m change 45.655%, first touch TP, hypothetical exit TP 47.816% → WIN
