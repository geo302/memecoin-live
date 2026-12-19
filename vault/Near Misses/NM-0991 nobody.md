---
near_miss: "NM-0991"
symbol: "nobody"
contract: "0x6bC93A4C3d28b122F08fa692bDC01cDe27354bcE"
detected_at: "2026-12-16T02:44:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/63=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.652
max_drawdown_pct: 0.0
chg_30m_pct: 29.652
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.56
hypothetical_outcome: "WIN"
smart_wallet_count: 33
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0991 nobody

Coin: [[nobody-6bc94bce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/63=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $33,300 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/63=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.652%, max drawdown 0.0%, 30m change 29.652%, first touch TP, hypothetical exit TP 20.56% → WIN
