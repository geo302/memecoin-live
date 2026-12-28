---
near_miss: "NM-2866"
symbol: "ETHCH"
contract: "0x64FA0991D77b3623F590A9f23ea270829985A1FF"
detected_at: "2026-12-20T16:33:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/76=1.14 (need >=2)"
margin_diff: -0.855
margin_diff_pct: -42.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.83
max_drawdown_pct: -1.941
chg_30m_pct: 3.83
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.774
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2866 ETHCH

Coin: [[ETHCH-64faa1ff]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/76=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +237% (need +50..+300), 1h +237% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $42,690 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/76=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.83%, max drawdown -1.941%, 30m change 3.83%, first touch neither, hypothetical exit F6_TIME 1.774% → WIN
