---
near_miss: "NM-4922"
symbol: "FMM"
contract: "0x8F29E367028957cFD2af269c4cCF1b5eaC2f97f3"
detected_at: "2026-12-25T23:59:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/51=1.14 (need >=2)"
margin_diff: -0.863
margin_diff_pct: -43.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.689
max_drawdown_pct: 0.0
chg_30m_pct: 50.689
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.214
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4922 FMM

Coin: [[FMM-8f2997f3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/51=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,967 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/51=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 50.689%, max drawdown 0.0%, 30m change 50.689%, first touch TP, hypothetical exit TP 31.214% → WIN
