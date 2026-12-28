---
near_miss: "NM-2678"
symbol: "INSTAR"
contract: "0x2d7d38E0237853b6ED9599a6582e775f263DACfe"
detected_at: "2026-12-20T08:00:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/70=1.03 (need >=2)"
margin_diff: -0.971
margin_diff_pct: -48.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.974
max_drawdown_pct: 0.0
chg_30m_pct: 53.974
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 50.925
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2678 INSTAR

Coin: [[INSTAR-2d7dacfe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/70=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $33,614 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/70=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.974%, max drawdown 0.0%, 30m change 53.974%, first touch TP, hypothetical exit TP 50.925% → WIN
