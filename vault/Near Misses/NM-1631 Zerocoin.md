---
near_miss: "NM-1631"
symbol: "Zerocoin"
contract: "0xd76EDfe47F88152BA1f7F1BfDbd07cE19bD0631a"
detected_at: "2026-12-18T00:13:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/75=1.27 (need >=2)"
margin_diff: -0.733
margin_diff_pct: -36.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.322
chg_30m_pct: -15.322
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.999
hypothetical_outcome: "LOSS"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1631 Zerocoin

Coin: [[Zerocoin-d76e631a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/75=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +245% (need +50..+300), 1h +245% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,785 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/75=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.322%, 30m change -15.322%, first touch SL, hypothetical exit STOP -16.999% → LOSS
