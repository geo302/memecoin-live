---
near_miss: "NM-4957"
symbol: "CUBAN"
contract: "0x8CC07AFBabc50d5eD9B743bd9EA61175A6c83430"
detected_at: "2026-12-26T01:43:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/50=1.38 (need >=2)"
margin_diff: -0.62
margin_diff_pct: -31.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.702
max_drawdown_pct: 0.0
chg_30m_pct: 3.702
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.648
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4957 CUBAN

Coin: [[CUBAN-8cc03430]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/50=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,949 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/50=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.702%, max drawdown 0.0%, 30m change 3.702%, first touch neither, hypothetical exit F6_TIME 1.648% → WIN
