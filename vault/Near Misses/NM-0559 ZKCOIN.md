---
near_miss: "NM-0559"
symbol: "ZKCOIN"
contract: "0x5c370e3d082220FCCA9143a052A870d0325c70Ed"
detected_at: "2026-12-13T00:43:33-05:00"
failed_check: "F1"
failed_detail: "5m +557% (need +50..+300), 1h +557% (need <= +3500)"
margin_diff: 257.0
margin_diff_pct: 85.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.65
chg_30m_pct: -3.709
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.615
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0559 ZKCOIN

Coin: [[ZKCOIN-5c3770ed]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +557% (need +50..+300), 1h +557% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +557% (need +50..+300), 1h +557% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $24,775 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/29=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.65%, 30m change -3.709%, first touch neither, hypothetical exit F6_TIME -5.615% → LOSS
