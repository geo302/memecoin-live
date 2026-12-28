---
near_miss: "NM-5318"
symbol: "5CHAN"
contract: "0x8c1526F58143bB03f090199b664565b71faF0e38"
detected_at: "2026-12-26T22:13:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 132/73=1.81 (need >=2)"
margin_diff: -0.192
margin_diff_pct: -9.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.161
max_drawdown_pct: 0.0
chg_30m_pct: 12.161
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.94
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5318 5CHAN

Coin: [[5CHAN-8c150e38]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 132/73=1.81 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $40,567 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 132/73=1.81 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.161%, max drawdown 0.0%, 30m change 12.161%, first touch neither, hypothetical exit TIME_30M 9.94% → WIN
