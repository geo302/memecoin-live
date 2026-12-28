---
near_miss: "NM-1831"
symbol: "WALTER"
contract: "0xec6E8713179E5cc2558971f77eb29CDDcB3F2835"
detected_at: "2026-12-18T13:13:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/71=1.23 (need >=2)"
margin_diff: -0.775
margin_diff_pct: -38.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -13.104
chg_30m_pct: -13.104
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.015
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1831 WALTER

Coin: [[WALTER-ec6e2835]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/71=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $40,306 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/71=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -13.104%, 30m change -13.104%, first touch SL, hypothetical exit STOP -11.015% → LOSS
