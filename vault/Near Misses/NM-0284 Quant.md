---
near_miss: "NM-0284"
symbol: "Quant"
contract: "0x7312944921D6843f2d04CDA1aD33f4a7B762FC01"
detected_at: "2026-12-08T11:03:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 2625/1860=1.41 (need >=2)"
margin_diff: -0.589
margin_diff_pct: -29.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -64.944
chg_30m_pct: -58.357
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.02
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0284 Quant

Coin: [[Quant-7312fc01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 2625/1860=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +56.38% (need +50..+300), 1h +1649% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 11.62 (need >=0.82)
- [[Rule F3]] PASS: liq $31,747 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 2625/1860=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -64.944%, 30m change -58.357%, first touch SL, hypothetical exit STOP -20.02% → LOSS
