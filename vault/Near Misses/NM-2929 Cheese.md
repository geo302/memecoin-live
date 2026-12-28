---
near_miss: "NM-2929"
symbol: "Cheese"
contract: "0x05F206806877C34DF599D234E808360Ea78cf80B"
detected_at: "2026-12-20T20:23:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/60=1.22 (need >=2)"
margin_diff: -0.783
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.499
max_drawdown_pct: 0.0
chg_30m_pct: 54.499
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.628
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2929 Cheese

Coin: [[Cheese-05f2f80b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/60=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $35,465 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/60=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.499%, max drawdown 0.0%, 30m change 54.499%, first touch TP, hypothetical exit TP 40.628% → WIN
