---
near_miss: "NM-0514"
symbol: "throwing"
contract: "0x85c7E9fbFF3E9d1aF016E59F5f0E5238dFB83E46"
detected_at: "2026-12-12T18:01:23-05:00"
failed_check: "F1"
failed_detail: "5m +529% (need +50..+300), 1h +529% (need <= +3500)"
margin_diff: 229.0
margin_diff_pct: 76.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.562
max_drawdown_pct: -1.714
chg_30m_pct: -1.714
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.66
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0514 throwing

Coin: [[throwing-85c73e46]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +529% (need +50..+300), 1h +529% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +529% (need +50..+300), 1h +529% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $23,966 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 67/33=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.562%, max drawdown -1.714%, 30m change -1.714%, first touch neither, hypothetical exit F6_TIME -3.66% → LOSS
