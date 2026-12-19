---
near_miss: "NM-0299"
symbol: "BASEMONKE"
contract: "0x64049eD0b53D05a80f9EA85a0b558DF2476Aba5e"
detected_at: "2026-12-08T14:31:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 372/352=1.06 (need >=2)"
margin_diff: -0.943
margin_diff_pct: -47.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 187.346
max_drawdown_pct: -9.121
chg_30m_pct: 77.098
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -10.921
hypothetical_outcome: "LOSS"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0299 BASEMONKE

Coin: [[BASEMONKE-6404ba5e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 372/352=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +1869% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.47 (need >=0.82)
- [[Rule F3]] PASS: liq $25,899 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 372/352=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 187.346%, max drawdown -9.121%, 30m change 77.098%, first touch SL, hypothetical exit STOP -10.921% → LOSS
