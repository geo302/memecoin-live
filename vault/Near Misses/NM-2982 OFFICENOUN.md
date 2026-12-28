---
near_miss: "NM-2982"
symbol: "OFFICENOUN"
contract: "0xf97f962Bcdb8427Be95156081c7740aFB3303B0a"
detected_at: "2026-12-21T00:20:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/67=1.18 (need >=2)"
margin_diff: -0.821
margin_diff_pct: -41.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.788
max_drawdown_pct: -13.398
chg_30m_pct: 17.788
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.113
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2982 OFFICENOUN

Coin: [[OFFICENOUN-f97f3b0a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/67=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $39,860 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/67=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.788%, max drawdown -13.398%, 30m change 17.788%, first touch SL, hypothetical exit STOP -15.113% → LOSS
