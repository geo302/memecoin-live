---
near_miss: "NM-1763"
symbol: "gitworth"
contract: "0x3471CA5FD0EeA8992EE84BeFAA3613348dcC3116"
detected_at: "2026-12-18T09:33:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/64=1.09 (need >=2)"
margin_diff: -0.906
margin_diff_pct: -45.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.662
max_drawdown_pct: 0.0
chg_30m_pct: 5.662
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.57
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1763 gitworth

Coin: [[gitworth-34713116]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/64=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $33,669 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/64=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.662%, max drawdown 0.0%, 30m change 5.662%, first touch neither, hypothetical exit F6_TIME 3.57% → WIN
