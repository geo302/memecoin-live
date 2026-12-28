---
near_miss: "NM-1016"
symbol: "Calla"
contract: "0xf9301a43188bDb29aCc925388D49B7207A480975"
detected_at: "2026-12-16T04:44:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/70=1.10 (need >=2)"
margin_diff: -0.9
margin_diff_pct: -45.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -12.518
chg_30m_pct: -12.518
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.879
hypothetical_outcome: "LOSS"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1016 Calla

Coin: [[Calla-f9300975]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/70=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $33,398 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/70=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -12.518%, 30m change -12.518%, first touch SL, hypothetical exit STOP -12.879% → LOSS
