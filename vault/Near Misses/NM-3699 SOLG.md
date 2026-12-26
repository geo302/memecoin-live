---
near_miss: "NM-3699"
symbol: "SOLG"
contract: "0x56ccF38B0fA2D0fB8fa8547558bef3cddD4CFbF8"
detected_at: "2026-12-22T22:29:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/51=1.08 (need >=2)"
margin_diff: -0.922
margin_diff_pct: -46.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.379
max_drawdown_pct: 0.0
chg_30m_pct: 48.379
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.583
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3699 SOLG

Coin: [[SOLG-56ccfbf8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/51=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +106% (need +50..+300), 1h +106% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $33,954 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/51=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.379%, max drawdown 0.0%, 30m change 48.379%, first touch TP, hypothetical exit TP 22.583% → WIN
