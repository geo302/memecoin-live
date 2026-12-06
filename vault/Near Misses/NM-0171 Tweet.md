---
near_miss: "NM-0171"
symbol: "Tweet"
contract: "0xc41785a40c00AfDE53dA90DF31B254Bd3293f777"
detected_at: "2026-12-06T05:55:01-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.181
margin_diff_pct: -22.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.671
max_drawdown_pct: 0.0
chg_30m_pct: 0.671
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.322
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0171 Tweet

Coin: [[Tweet-c417f777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +54.71% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $21,538 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 99/46=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.671%, max drawdown 0.0%, 30m change 0.671%, first touch neither, hypothetical exit F6_TIME -1.322% → LOSS
