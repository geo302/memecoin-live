---
near_miss: "NM-2586"
symbol: "Michu"
contract: "0x9a96F54337CC94CEB58aA0C9D0BCC0b082D51216"
detected_at: "2026-12-20T02:54:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/73=1.10 (need >=2)"
margin_diff: -0.904
margin_diff_pct: -45.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -18.506
chg_30m_pct: -18.506
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -10.921
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2586 Michu

Coin: [[Michu-9a961216]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/73=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,583 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/73=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -18.506%, 30m change -18.506%, first touch SL, hypothetical exit STOP -10.921% → LOSS
