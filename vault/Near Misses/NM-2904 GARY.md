---
near_miss: "NM-2904"
symbol: "GARY"
contract: "0x34761EBCD19E9F530fbe188b5fa6d8A088AA0930"
detected_at: "2026-12-20T18:39:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/75=1.12 (need >=2)"
margin_diff: -0.88
margin_diff_pct: -44.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.834
max_drawdown_pct: 0.0
chg_30m_pct: 30.834
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.244
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2904 GARY

Coin: [[GARY-34760930]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/75=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,111 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/75=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.834%, max drawdown 0.0%, 30m change 30.834%, first touch TP, hypothetical exit TP 28.244% → WIN
