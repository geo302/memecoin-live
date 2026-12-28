---
near_miss: "NM-0575"
symbol: "YARANAIKA"
contract: "0x9C6A1006Ea0De5c6911aEF90fEc3395236C9AA58"
detected_at: "2026-12-13T03:28:05-05:00"
failed_check: "F1"
failed_detail: "5m +540% (need +50..+300), 1h +540% (need <= +3500)"
margin_diff: 240.0
margin_diff_pct: 80.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0575 YARANAIKA

Coin: [[YARANAIKA-9c6aaa58]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +540% (need +50..+300), 1h +540% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +540% (need +50..+300), 1h +540% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $24,478 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 63/30=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
