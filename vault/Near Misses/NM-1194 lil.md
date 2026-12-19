---
near_miss: "NM-1194"
symbol: "lil"
contract: "0x44539bd611D808fa9cC9e7Fc0804fcCcD8113cd4"
detected_at: "2026-12-16T19:26:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/79=1.06 (need >=2)"
margin_diff: -0.937
margin_diff_pct: -46.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.192
max_drawdown_pct: -8.826
chg_30m_pct: 6.192
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.089
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1194 lil

Coin: [[lil-44533cd4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/79=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $33,863 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/79=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.192%, max drawdown -8.826%, 30m change 6.192%, first touch neither, hypothetical exit F6_TIME 4.089% → WIN
