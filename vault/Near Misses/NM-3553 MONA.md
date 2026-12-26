---
near_miss: "NM-3553"
symbol: "MONA"
contract: "0xCD80c7b2c65A6969D78E409d2433a60d043c7560"
detected_at: "2026-12-22T13:51:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/56=1.11 (need >=2)"
margin_diff: -0.893
margin_diff_pct: -44.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.647
max_drawdown_pct: 0.0
chg_30m_pct: 24.839
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.0
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3553 MONA

Coin: [[MONA-cd807560]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/56=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +208% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,845 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/56=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.647%, max drawdown 0.0%, 30m change 24.839%, first touch TP, hypothetical exit TP 31.0% → WIN
