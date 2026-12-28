---
near_miss: "NM-3647"
symbol: "PIZZA"
contract: "0x50aA4bd584Ae7cDccA30BbB8A1415aD4661F0b07"
detected_at: "2026-12-22T19:48:25-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.43 (need >=0.82)"
margin_diff: -0.393
margin_diff_pct: -47.93
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 348.317
max_drawdown_pct: -22.888
chg_30m_pct: 252.333
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -24.415
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3647 PIZZA

Coin: [[PIZZA-50aa0b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.43 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +100% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.43 (need >=0.82)
- [[Rule F3]] PASS: liq $30,274 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/34=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 348.317%, max drawdown -22.888%, 30m change 252.333%, first touch SL, hypothetical exit BREAKEVEN -24.415% → LOSS
