---
near_miss: "NM-4904"
symbol: "BIBLE"
contract: "0xC03ff15808fD1744ea42bb61dBBF2a82E9E9D22A"
detected_at: "2026-12-25T23:09:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/56=1.30 (need >=2)"
margin_diff: -0.696
margin_diff_pct: -34.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.026
max_drawdown_pct: 0.0
chg_30m_pct: 42.026
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.108
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4904 BIBLE

Coin: [[BIBLE-c03fd22a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/56=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +240% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $43,231 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/56=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.026%, max drawdown 0.0%, 30m change 42.026%, first touch TP, hypothetical exit TP 19.108% → WIN
