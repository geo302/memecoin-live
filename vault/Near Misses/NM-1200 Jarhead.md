---
near_miss: "NM-1200"
symbol: "Jarhead"
contract: "0xd77cb326F2c8800470bCf9aF55E5e3401a03443A"
detected_at: "2026-12-16T19:53:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/73=1.11 (need >=2)"
margin_diff: -0.89
margin_diff_pct: -44.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.827
chg_30m_pct: -13.129
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.514
hypothetical_outcome: "LOSS"
smart_wallet_count: 40
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1200 Jarhead

Coin: [[Jarhead-d77c443a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/73=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $35,509 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/73=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.827%, 30m change -13.129%, first touch SL, hypothetical exit STOP -16.514% → LOSS
