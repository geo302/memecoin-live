---
near_miss: "NM-5214"
symbol: "TRUMP"
contract: "0xF5bF21D5a8F8663d8e24Cfc8d499ebA74eCcfA06"
detected_at: "2026-12-26T15:58:47-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.54 (need >=0.82)"
margin_diff: -0.278
margin_diff_pct: -33.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.554
max_drawdown_pct: 0.0
chg_30m_pct: 13.554
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.306
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5214 TRUMP

Coin: [[TRUMP-f5bffa06]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.54 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.54 (need >=0.82)
- [[Rule F3]] PASS: liq $35,516 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/26=2.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.554%, max drawdown 0.0%, 30m change 13.554%, first touch neither, hypothetical exit TIME_30M 11.306% → WIN
