---
near_miss: "NM-1889"
symbol: "SILAS"
contract: "0x2a728Efbf01b1B593d658428ca2438E6A8E4db46"
detected_at: "2026-12-18T16:00:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/72=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.274
max_drawdown_pct: 0.0
chg_30m_pct: 5.155
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.072
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1889 SILAS

Coin: [[SILAS-2a72db46]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/72=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,673 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/72=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 7.274%, max drawdown 0.0%, 30m change 5.155%, first touch neither, hypothetical exit F6_TIME 3.072% → WIN
