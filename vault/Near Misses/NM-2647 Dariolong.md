---
near_miss: "NM-2647"
symbol: "Dariolong"
contract: "0x36b4Df814402B121d380D9836a4a276b39c69138"
detected_at: "2026-12-20T06:14:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/69=1.28 (need >=2)"
margin_diff: -0.725
margin_diff_pct: -36.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.082
max_drawdown_pct: 0.0
chg_30m_pct: 4.87
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.794
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2647 Dariolong

Coin: [[Dariolong-36b49138]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/69=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +225% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $41,915 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/69=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.082%, max drawdown 0.0%, 30m change 4.87%, first touch neither, hypothetical exit F6_TIME 2.794% → WIN
