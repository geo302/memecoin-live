---
near_miss: "NM-3429"
symbol: "FABLET"
contract: "0x74175b86a5c2C3b4E1e7dA829f51EecFc6730B07"
detected_at: "2026-12-22T05:41:44-05:00"
failed_check: "F1"
failed_detail: "5m +3.64% (need +50..+300), 1h +560% (need <= +3500)"
margin_diff: -46.36
margin_diff_pct: -92.72
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.887
max_drawdown_pct: -7.867
chg_30m_pct: 41.235
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.638
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3429 FABLET

Coin: [[FABLET-74170b07]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +3.64% (need +50..+300), 1h +560% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +3.64% (need +50..+300), 1h +560% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.63 (need >=0.82)
- [[Rule F3]] PASS: liq $60,948 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 584/285=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 42.887%, max drawdown -7.867%, 30m change 41.235%, first touch TP, hypothetical exit F6_TIME 4.638% → WIN
