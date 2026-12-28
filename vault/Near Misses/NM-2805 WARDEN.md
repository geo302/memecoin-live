---
near_miss: "NM-2805"
symbol: "WARDEN"
contract: "0xBF2e30F8497fBA3c34B04Af03A64378295107C1A"
detected_at: "2026-12-20T14:00:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/84=1.15 (need >=2)"
margin_diff: -0.845
margin_diff_pct: -42.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.467
max_drawdown_pct: -1.331
chg_30m_pct: 9.467
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.3
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2805 WARDEN

Coin: [[WARDEN-bf2e7c1a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/84=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +248% (need +50..+300), 1h +248% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $43,515 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/84=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.467%, max drawdown -1.331%, 30m change 9.467%, first touch neither, hypothetical exit F6_TIME 7.3% → WIN
