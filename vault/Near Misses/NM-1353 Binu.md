---
near_miss: "NM-1353"
symbol: "Binu"
contract: "0x8b67B86cc66f4c40D2bD4589425adda33C544df2"
detected_at: "2026-12-17T06:33:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/67=1.21 (need >=2)"
margin_diff: -0.791
margin_diff_pct: -39.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.907
max_drawdown_pct: 0.0
chg_30m_pct: 8.097
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.957
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1353 Binu

Coin: [[Binu-8b674df2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/67=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $35,698 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/67=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.907%, max drawdown 0.0%, 30m change 8.097%, first touch neither, hypothetical exit F6_TIME 5.957% → WIN
