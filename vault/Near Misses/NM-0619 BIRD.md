---
near_miss: "NM-0619"
symbol: "BIRD"
contract: "0xb229E0483CF8Af0B8C19F2CAd1e59aa28199718B"
detected_at: "2026-12-13T09:43:54-05:00"
failed_check: "F1"
failed_detail: "5m +524% (need +50..+300), 1h +524% (need <= +3500)"
margin_diff: 224.0
margin_diff_pct: 74.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.039
max_drawdown_pct: 0.0
chg_30m_pct: 12.604
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.92
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0619 BIRD

Coin: [[BIRD-b229718b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +524% (need +50..+300), 1h +524% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +524% (need +50..+300), 1h +524% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $24,054 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/28=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.039%, max drawdown 0.0%, 30m change 12.604%, first touch neither, hypothetical exit BREAKEVEN -1.92% → LOSS
