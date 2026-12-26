---
near_miss: "NM-3494"
symbol: "Grinch"
contract: "0x5f0699F1562B307da2c3442458dEdc46758a39d1"
detected_at: "2026-12-22T09:20:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/62=1.32 (need >=2)"
margin_diff: -0.677
margin_diff_pct: -33.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.37
max_drawdown_pct: 0.0
chg_30m_pct: 12.37
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.145
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3494 Grinch

Coin: [[Grinch-5f0639d1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/62=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,154 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/62=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.37%, max drawdown 0.0%, 30m change 12.37%, first touch neither, hypothetical exit TIME_30M 10.145% → WIN
