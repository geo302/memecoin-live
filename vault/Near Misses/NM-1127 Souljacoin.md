---
near_miss: "NM-1127"
symbol: "Souljacoin"
contract: "0xf8917260CcB1942a6c9B479986A59BFF441f1F6D"
detected_at: "2026-12-16T14:14:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/70=1.06 (need >=2)"
margin_diff: -0.943
margin_diff_pct: -47.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.309
max_drawdown_pct: 0.0
chg_30m_pct: 21.309
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.907
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1127 Souljacoin

Coin: [[Souljacoin-f8911f6d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/70=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $31,045 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/70=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 21.309%, max drawdown 0.0%, 30m change 21.309%, first touch TP, hypothetical exit TP 18.907% → WIN
