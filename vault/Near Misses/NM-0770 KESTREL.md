---
near_miss: "NM-0770"
symbol: "KESTREL"
contract: "0x833f9097b9dbAE54a73A15D48ca26b4c00a93677"
detected_at: "2026-12-15T09:10:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/70=1.26 (need >=2)"
margin_diff: -0.743
margin_diff_pct: -37.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.521
chg_30m_pct: -9.521
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.313
hypothetical_outcome: "LOSS"
smart_wallet_count: 43
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0770 KESTREL

Coin: [[KESTREL-833f3677]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/70=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $36,711 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/70=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.521%, 30m change -9.521%, first touch SL, hypothetical exit STOP -11.313% → LOSS
