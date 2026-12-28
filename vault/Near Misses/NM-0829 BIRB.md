---
near_miss: "NM-0829"
symbol: "BIRB"
contract: "0xb2e2F6E7b18DCE3b99208FB01d53BD34611991dD"
detected_at: "2026-12-15T13:47:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/81=1.20 (need >=2)"
margin_diff: -0.802
margin_diff_pct: -40.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.973
max_drawdown_pct: 0.0
chg_30m_pct: 2.973
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.934
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0829 BIRB

Coin: [[BIRB-b2e291dd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/81=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $37,670 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/81=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.973%, max drawdown 0.0%, 30m change 2.973%, first touch neither, hypothetical exit F6_TIME 0.934% → WIN
