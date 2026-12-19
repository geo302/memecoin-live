---
near_miss: "NM-0389"
symbol: "bob"
contract: "0x00a4535dF2F7091829A81A37D56f5B1940f5971F"
detected_at: "2026-12-10T12:03:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 265/337=0.79 (need >=2)"
margin_diff: -1.214
margin_diff_pct: -60.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -17.628
chg_30m_pct: -17.628
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.681
hypothetical_outcome: "LOSS"
smart_wallet_count: 56
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0389 bob

Coin: [[bob-00a4971f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 265/337=0.79 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+300), 1h +490% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.47 (need >=0.82)
- [[Rule F3]] PASS: liq $25,163 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 265/337=0.79 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -17.628%, 30m change -17.628%, first touch SL, hypothetical exit STOP -18.681% → LOSS
