---
near_miss: "NM-2385"
symbol: "INSTAR"
contract: "0x299080aE4A6D7249C0820C4b537Ff64BD9830C59"
detected_at: "2026-12-19T16:25:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/62=1.05 (need >=2)"
margin_diff: -0.952
margin_diff_pct: -47.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.571
max_drawdown_pct: 0.0
chg_30m_pct: 43.571
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.728
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2385 INSTAR

Coin: [[INSTAR-29900c59]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/62=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,231 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/62=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.571%, max drawdown 0.0%, 30m change 43.571%, first touch TP, hypothetical exit TP 40.728% → WIN
