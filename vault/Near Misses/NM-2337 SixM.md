---
near_miss: "NM-2337"
symbol: "SixM"
contract: "0x5F6C70F1d7bc8F65d40915D0e493781EF1d4e6FB"
detected_at: "2026-12-19T13:54:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/69=1.26 (need >=2)"
margin_diff: -0.739
margin_diff_pct: -36.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.762
max_drawdown_pct: 0.0
chg_30m_pct: 32.762
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.007
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2337 SixM

Coin: [[SixM-5f6ce6fb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/69=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $41,008 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/69=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.762%, max drawdown 0.0%, 30m change 32.762%, first touch TP, hypothetical exit TP 20.007% → WIN
