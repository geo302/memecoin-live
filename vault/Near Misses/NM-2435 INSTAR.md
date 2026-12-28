---
near_miss: "NM-2435"
symbol: "INSTAR"
contract: "0xd903bc95AE88B581E50a0cfd6dFc4f0bE7430963"
detected_at: "2026-12-19T19:04:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/77=1.05 (need >=2)"
margin_diff: -0.948
margin_diff_pct: -47.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.258
max_drawdown_pct: 0.0
chg_30m_pct: 32.258
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.428
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2435 INSTAR

Coin: [[INSTAR-d9030963]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/77=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $36,930 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/77=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.258%, max drawdown 0.0%, 30m change 32.258%, first touch TP, hypothetical exit TP 28.428% → WIN
