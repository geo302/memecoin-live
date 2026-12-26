---
near_miss: "NM-2865"
symbol: "ETHCH"
contract: "0x5507FCB1D6Dd7728Bc29CA10cE87F53373B6c5CB"
detected_at: "2026-12-20T16:33:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 157/136=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.507
max_drawdown_pct: -3.423
chg_30m_pct: 4.507
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.437
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2865 ETHCH

Coin: [[ETHCH-5507c5cb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 157/136=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +973% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.88 (need >=0.82)
- [[Rule F3]] PASS: liq $32,957 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 157/136=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.507%, max drawdown -3.423%, 30m change 4.507%, first touch neither, hypothetical exit F6_TIME 2.437% → WIN
