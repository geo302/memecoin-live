---
near_miss: "NM-0442"
symbol: "ENERGY"
contract: "0xDeA485055588dD525aBDe2Fd30Dbb463d87D8657"
detected_at: "2026-12-11T21:58:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1693/996=1.70 (need >=2)"
margin_diff: -0.3
margin_diff_pct: -15.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.965
max_drawdown_pct: -10.02
chg_30m_pct: 35.691
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.801
hypothetical_outcome: "LOSS"
smart_wallet_count: 10
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0442 ENERGY

Coin: [[ENERGY-dea48657]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1693/996=1.70 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +56.51% (need +50..+300), 1h +498% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 15.94 (need >=0.82)
- [[Rule F3]] PASS: liq $28,380 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1693/996=1.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/?%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 38.965%, max drawdown -10.02%, 30m change 35.691%, first touch SL, hypothetical exit STOP -11.801% → LOSS
