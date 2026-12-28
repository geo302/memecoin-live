---
near_miss: "NM-4964"
symbol: "CUBAN"
contract: "0xCF88115Dd22b689F3cE4cEf81D1aB6859f586689"
detected_at: "2026-12-26T02:03:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/67=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.648
chg_30m_pct: -15.648
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.318
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4964 CUBAN

Coin: [[CUBAN-cf886689]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/67=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $44,151 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/67=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.648%, 30m change -15.648%, first touch SL, hypothetical exit STOP -17.318% → LOSS
