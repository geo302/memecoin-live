---
near_miss: "NM-3366"
symbol: "Pilly"
contract: "0x055EC0B1e300D29b37427A8e2cA1374112063b0f"
detected_at: "2026-12-22T02:26:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/62=1.26 (need >=2)"
margin_diff: -0.742
margin_diff_pct: -37.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.732
max_drawdown_pct: 0.0
chg_30m_pct: 15.732
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.44
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3366 Pilly

Coin: [[Pilly-055e3b0f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/62=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $36,828 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/62=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.732%, max drawdown 0.0%, 30m change 15.732%, first touch neither, hypothetical exit TIME_30M 13.44% → WIN
