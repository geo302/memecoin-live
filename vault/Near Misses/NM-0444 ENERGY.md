---
near_miss: "NM-0444"
symbol: "ENERGY"
contract: "0xDeA485055588dD525aBDe2Fd30Dbb463d87D8657"
detected_at: "2026-12-11T22:41:53-05:00"
failed_check: "F1"
failed_detail: "5m +8.76% (need +50..+300), 1h +136% (need <= +3500)"
margin_diff: -41.24
margin_diff_pct: -82.48
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.134
max_drawdown_pct: -99.347
chg_30m_pct: -99.346
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.107
hypothetical_outcome: "LOSS"
smart_wallet_count: 10
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0444 ENERGY

Coin: [[ENERGY-dea48657]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +8.76% (need +50..+300), 1h +136% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +8.76% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 12.11 (need >=0.82)
- [[Rule F3]] PASS: liq $34,675 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 1136/548=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/?%, top10 7.7%, LP locked 100% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 0.134%, max drawdown -99.347%, 30m change -99.346%, first touch SL, hypothetical exit STOP -12.107% → LOSS
