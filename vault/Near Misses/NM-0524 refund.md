---
near_miss: "NM-0524"
symbol: "refund"
contract: "0x3cebD0321aa51a1ee03aF39189564070D85746b9"
detected_at: "2026-12-12T19:33:19-05:00"
failed_check: "F1"
failed_detail: "5m +459% (need +50..+300), 1h +459% (need <= +3500)"
margin_diff: 159.0
margin_diff_pct: 53.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.838
max_drawdown_pct: -12.552
chg_30m_pct: 19.838
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.284
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0524 refund

Coin: [[refund-3ceb46b9]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +459% (need +50..+300), 1h +459% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +459% (need +50..+300), 1h +459% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $22,489 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 50/24=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.838%, max drawdown -12.552%, 30m change 19.838%, first touch SL, hypothetical exit STOP -14.284% → LOSS
