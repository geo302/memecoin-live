---
near_miss: "NM-3437"
symbol: "솔라나"
contract: "0x250A61085B380Eb0547D081c115535C7FD2b7449"
detected_at: "2026-12-22T06:03:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/60=1.30 (need >=2)"
margin_diff: -0.7
margin_diff_pct: -35.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.784
max_drawdown_pct: -2.149
chg_30m_pct: 30.784
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.194
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3437 coin

Coin: [[coin-250a7449]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/60=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $37,499 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/60=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.784%, max drawdown -2.149%, 30m change 30.784%, first touch TP, hypothetical exit TP 28.194% → WIN
