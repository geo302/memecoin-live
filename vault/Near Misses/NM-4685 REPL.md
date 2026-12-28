---
near_miss: "NM-4685"
symbol: "REPL"
contract: "0xDB7Cd3c4C62C8a73644613293D9Cd966d6814b4e"
detected_at: "2026-12-25T09:50:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/47=1.17 (need >=2)"
margin_diff: -0.83
margin_diff_pct: -41.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.95
max_drawdown_pct: 0.0
chg_30m_pct: 8.95
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.793
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4685 REPL

Coin: [[REPL-db7c4b4e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/47=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,401 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/47=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.95%, max drawdown 0.0%, 30m change 8.95%, first touch neither, hypothetical exit F6_TIME 6.793% → WIN
