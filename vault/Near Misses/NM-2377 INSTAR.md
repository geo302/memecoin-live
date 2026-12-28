---
near_miss: "NM-2377"
symbol: "INSTAR"
contract: "0xa6D5014344b8deC6E09DA6E731df6805A594FE1A"
detected_at: "2026-12-19T15:56:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/90=0.99 (need >=2)"
margin_diff: -1.011
margin_diff_pct: -50.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.399
max_drawdown_pct: 0.0
chg_30m_pct: 23.399
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.955
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2377 INSTAR

Coin: [[INSTAR-a6d5fe1a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/90=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $38,906 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/90=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.399%, max drawdown 0.0%, 30m change 23.399%, first touch TP, hypothetical exit TP 20.955% → WIN
