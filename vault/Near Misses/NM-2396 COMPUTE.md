---
near_miss: "NM-2396"
symbol: "COMPUTE"
contract: "0xcdDE1Bd8A8982d275F6d49fa489285faCCa2F05c"
detected_at: "2026-12-19T16:57:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/54=1.28 (need >=2)"
margin_diff: -0.722
margin_diff_pct: -36.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.636
max_drawdown_pct: 0.0
chg_30m_pct: 9.636
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.465
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2396 COMPUTE

Coin: [[COMPUTE-cddef05c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/54=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,180 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/54=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.636%, max drawdown 0.0%, 30m change 9.636%, first touch neither, hypothetical exit F6_TIME 7.465% → WIN
