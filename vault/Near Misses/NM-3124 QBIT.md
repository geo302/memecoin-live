---
near_miss: "NM-3124"
symbol: "QBIT"
contract: "0x5c903f1A036E9FBB6C19693ACE2dA1012f9379C5"
detected_at: "2026-12-21T11:00:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/70=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.808
max_drawdown_pct: 0.0
chg_30m_pct: 26.808
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.297
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3124 QBIT

Coin: [[QBIT-5c9079c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/70=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $33,667 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/70=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.808%, max drawdown 0.0%, 30m change 26.808%, first touch TP, hypothetical exit TP 24.297% → WIN
