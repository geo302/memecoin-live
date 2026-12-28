---
near_miss: "NM-1352"
symbol: "Binu"
contract: "0x0202d8762Ec15daF524b7922f72e6bECE7aBd0c9"
detected_at: "2026-12-17T06:29:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/60=1.23 (need >=2)"
margin_diff: -0.767
margin_diff_pct: -38.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.772
max_drawdown_pct: -7.921
chg_30m_pct: 2.772
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.737
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1352 Binu

Coin: [[Binu-0202d0c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/60=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $36,128 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/60=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.772%, max drawdown -7.921%, 30m change 2.772%, first touch neither, hypothetical exit F6_TIME 0.737% → WIN
