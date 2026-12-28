---
near_miss: "NM-4675"
symbol: "JELLYT"
contract: "0x17bf93Fe61a8525E96a2e07aB95A07a203517359"
detected_at: "2026-12-25T09:09:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/50=1.32 (need >=2)"
margin_diff: -0.68
margin_diff_pct: -34.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.198
max_drawdown_pct: 0.0
chg_30m_pct: 40.731
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 48.204
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4675 JELLYT

Coin: [[JELLYT-17bf7359]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/50=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,984 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/50=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.198%, max drawdown 0.0%, 30m change 40.731%, first touch TP, hypothetical exit TP 48.204% → WIN
