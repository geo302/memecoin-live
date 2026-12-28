---
near_miss: "NM-2595"
symbol: "RENTR"
contract: "0xA67213367f9E91bfE3Ebe8a737A32503b2fda42C"
detected_at: "2026-12-20T03:16:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 137/110=1.25 (need >=2)"
margin_diff: -0.755
margin_diff_pct: -37.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.075
max_drawdown_pct: 0.0
chg_30m_pct: 13.075
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.836
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2595 RENTR

Coin: [[RENTR-a672a42c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 137/110=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +910% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.74 (need >=0.82)
- [[Rule F3]] PASS: liq $32,090 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 137/110=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.075%, max drawdown 0.0%, 30m change 13.075%, first touch neither, hypothetical exit TIME_30M 10.836% → WIN
