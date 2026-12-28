---
near_miss: "NM-1173"
symbol: "XingXing"
contract: "0x0CFD73c8CB8afCc56fE20b7F096e863Ae1498cAD"
detected_at: "2026-12-16T18:00:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/60=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.663
max_drawdown_pct: 0.0
chg_30m_pct: 0.191
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.793
hypothetical_outcome: "LOSS"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1173 XingXing

Coin: [[XingXing-0cfd8cad]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/60=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,839 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/60=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.663%, max drawdown 0.0%, 30m change 0.191%, first touch neither, hypothetical exit F6_TIME -1.793% → LOSS
