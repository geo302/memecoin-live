---
near_miss: "NM-3603"
symbol: "eCat"
contract: "0x977d06B023A9C30a63fe514C906FB469BbDa2E3D"
detected_at: "2026-12-22T17:03:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/75=1.27 (need >=2)"
margin_diff: -0.733
margin_diff_pct: -36.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.687
max_drawdown_pct: -9.351
chg_30m_pct: -9.351
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.146
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3603 eCat

Coin: [[eCat-977d2e3d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/75=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +242% (need +50..+300), 1h +242% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $43,127 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/75=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.687%, max drawdown -9.351%, 30m change -9.351%, first touch SL, hypothetical exit STOP -11.146% → LOSS
