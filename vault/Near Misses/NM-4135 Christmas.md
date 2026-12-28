---
near_miss: "NM-4135"
symbol: "Christmas"
contract: "0x0B393112606f6d8C101ff2c64A712d18Fd6FDDB6"
detected_at: "2026-12-24T02:09:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/45=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.614
max_drawdown_pct: 0.0
chg_30m_pct: 22.639
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.087
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4135 Christmas

Coin: [[Christmas-0b39ddb6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/45=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $35,880 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/45=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.614%, max drawdown 0.0%, 30m change 22.639%, first touch TP, hypothetical exit TP 25.087% → WIN
