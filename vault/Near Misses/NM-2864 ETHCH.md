---
near_miss: "NM-2864"
symbol: "ETHCH"
contract: "0x01B7c27B3e5E6042FB4a0979ee987309b00241b8"
detected_at: "2026-12-20T16:30:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/68=1.29 (need >=2)"
margin_diff: -0.706
margin_diff_pct: -35.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.392
max_drawdown_pct: 0.0
chg_30m_pct: 21.392
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.988
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2864 ETHCH

Coin: [[ETHCH-01b741b8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/68=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $38,202 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/68=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.392%, max drawdown 0.0%, 30m change 21.392%, first touch TP, hypothetical exit TP 18.988% → WIN
