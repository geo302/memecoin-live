---
near_miss: "NM-4236"
symbol: "TYPTO"
contract: "0x2e3538e61b3054416c1c61738eEa50aB826c920d"
detected_at: "2026-12-24T07:26:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.43 (need >=0.82)"
margin_diff: -0.391
margin_diff_pct: -47.68
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 153.302
max_drawdown_pct: -28.579
chg_30m_pct: -17.459
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -29.993
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4236 TYPTO

Coin: [[TYPTO-2e35920d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.43 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +246% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.43 (need >=0.82)
- [[Rule F3]] PASS: liq $29,781 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 33/8=4.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 153.302%, max drawdown -28.579%, 30m change -17.459%, first touch SL, hypothetical exit STOP -29.993% → LOSS
