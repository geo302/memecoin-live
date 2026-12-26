---
near_miss: "NM-2543"
symbol: "INSTAR"
contract: "0x54686A6F5C0eD7991E66027a9cCd35F3E562C257"
detected_at: "2026-12-20T00:42:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 128/97=1.32 (need >=2)"
margin_diff: -0.68
margin_diff_pct: -34.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.513
max_drawdown_pct: -0.405
chg_30m_pct: 20.513
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.126
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2543 INSTAR

Coin: [[INSTAR-5468c257]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 128/97=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +285% (need +50..+300), 1h +811% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.73 (need >=0.82)
- [[Rule F3]] PASS: liq $30,258 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 128/97=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.513%, max drawdown -0.405%, 30m change 20.513%, first touch neither, hypothetical exit TIME_30M 18.126% → WIN
