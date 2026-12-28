---
near_miss: "NM-0177"
symbol: "Higher"
contract: "0x27b03E439d2CDabF4E50Fe612cE58B71DEf0d777"
detected_at: "2026-12-06T06:43:29-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.212
margin_diff_pct: -25.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.794
max_drawdown_pct: 0.0
chg_30m_pct: 6.794
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.679
hypothetical_outcome: "WIN"
smart_wallet_count: 53
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0177 Higher

Coin: [[Higher-27b0d777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $21,080 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/41=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.794%, max drawdown 0.0%, 30m change 6.794%, first touch neither, hypothetical exit F6_TIME 4.679% → WIN
