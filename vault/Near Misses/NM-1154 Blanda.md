---
near_miss: "NM-1154"
symbol: "Blanda"
contract: "0x856DF9259c2A679016EFDaE3Be3A2e440bfE4a35"
detected_at: "2026-12-16T16:20:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/74=1.14 (need >=2)"
margin_diff: -0.865
margin_diff_pct: -43.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.782
max_drawdown_pct: 0.0
chg_30m_pct: 15.782
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.489
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1154 Blanda

Coin: [[Blanda-856d4a35]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/74=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $32,956 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/74=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.782%, max drawdown 0.0%, 30m change 15.782%, first touch neither, hypothetical exit TIME_30M 13.489% → WIN
