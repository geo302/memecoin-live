---
near_miss: "NM-1491"
symbol: "AssCoin"
contract: "0x11d667DA0696717e0810A45f7B9DE52aBBcC2C04"
detected_at: "2026-12-17T14:55:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/65=1.11 (need >=2)"
margin_diff: -0.892
margin_diff_pct: -44.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.603
max_drawdown_pct: 0.0
chg_30m_pct: 35.252
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.898
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1491 AssCoin

Coin: [[AssCoin-11d62c04]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/65=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $35,523 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/65=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.603%, max drawdown 0.0%, 30m change 35.252%, first touch TP, hypothetical exit TP 33.898% → WIN
