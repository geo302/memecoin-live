---
near_miss: "NM-2024"
symbol: "Santa"
contract: "0x24D903789e8292CEB32a1AaCeebd794c3564a387"
detected_at: "2026-12-18T23:10:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/67=1.12 (need >=2)"
margin_diff: -0.881
margin_diff_pct: -44.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.869
max_drawdown_pct: -4.88
chg_30m_pct: 37.834
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.891
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2024 Santa

Coin: [[Santa-24d9a387]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/67=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $37,483 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/67=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 50.869%, max drawdown -4.88%, 30m change 37.834%, first touch TP, hypothetical exit TP 35.891% → WIN
