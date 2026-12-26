---
near_miss: "NM-3719"
symbol: "SOLG"
contract: "0x4AB6EeadD9e91B48C7F6906128509125a7Dfe8df"
detected_at: "2026-12-23T00:09:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/51=1.37 (need >=2)"
margin_diff: -0.627
margin_diff_pct: -31.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -17.077
chg_30m_pct: -3.975
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.719
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3719 SOLG

Coin: [[SOLG-4ab6e8df]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/51=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,443 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/51=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -17.077%, 30m change -3.975%, first touch SL, hypothetical exit STOP -18.719% → LOSS
