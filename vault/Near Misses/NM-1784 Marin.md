---
near_miss: "NM-1784"
symbol: "Marin"
contract: "0x4d7f006cd12b77496fe865CF023Bd617634de9ab"
detected_at: "2026-12-18T10:44:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/58=1.57 (need >=2)"
margin_diff: -0.431
margin_diff_pct: -21.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.721
max_drawdown_pct: -8.108
chg_30m_pct: 0.721
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.274
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1784 Marin

Coin: [[Marin-4d7fe9ab]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/58=1.57 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +614% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.48 (need >=0.82)
- [[Rule F3]] PASS: liq $25,597 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/58=1.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.721%, max drawdown -8.108%, 30m change 0.721%, first touch neither, hypothetical exit F6_TIME -1.274% → LOSS
