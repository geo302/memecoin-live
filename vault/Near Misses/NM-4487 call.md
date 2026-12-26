---
near_miss: "NM-4487"
symbol: "call"
contract: "0x05702Af721127a0f55199fb33CC54E21Daea7652"
detected_at: "2026-12-24T21:57:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/66=1.05 (need >=2)"
margin_diff: -0.955
margin_diff_pct: -47.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.64
max_drawdown_pct: 0.0
chg_30m_pct: 23.64
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.192
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4487 call

Coin: [[call-05707652]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/66=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $38,145 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/66=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.64%, max drawdown 0.0%, 30m change 23.64%, first touch TP, hypothetical exit TP 21.192% → WIN
