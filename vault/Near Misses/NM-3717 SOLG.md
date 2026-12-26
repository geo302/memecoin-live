---
near_miss: "NM-3717"
symbol: "SOLG"
contract: "0x923D772235d5F901d2BC1a94d6897eb9D626293c"
detected_at: "2026-12-22T23:59:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/51=1.22 (need >=2)"
margin_diff: -0.784
margin_diff_pct: -39.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.931
max_drawdown_pct: 0.0
chg_30m_pct: 40.931
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.831
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3717 SOLG

Coin: [[SOLG-923d293c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/51=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,600 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/51=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.931%, max drawdown 0.0%, 30m change 40.931%, first touch TP, hypothetical exit TP 20.831% → WIN
