---
near_miss: "NM-0570"
symbol: "Gro"
contract: "0xc3f02fFC39Bcd22b536cd1F356F8f06360B3d899"
detected_at: "2026-12-13T02:31:27-05:00"
failed_check: "F1"
failed_detail: "5m +594% (need +50..+300), 1h +594% (need <= +3500)"
margin_diff: 294.0
margin_diff_pct: 98.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.183
max_drawdown_pct: -4.029
chg_30m_pct: -1.74
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.686
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0570 Gro

Coin: [[Gro-c3f0d899]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +594% (need +50..+300), 1h +594% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +594% (need +50..+300), 1h +594% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $25,533 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/30=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.183%, max drawdown -4.029%, 30m change -1.74%, first touch neither, hypothetical exit F6_TIME -3.686% → LOSS
