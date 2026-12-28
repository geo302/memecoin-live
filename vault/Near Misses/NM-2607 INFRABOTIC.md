---
near_miss: "NM-2607"
symbol: "INFRABOTIC"
contract: "0xEf3046e77fED09D287F415269E2311B0886D23b9"
detected_at: "2026-12-20T03:47:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 138/106=1.30 (need >=2)"
margin_diff: -0.698
margin_diff_pct: -34.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.266
chg_30m_pct: -0.266
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.241
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2607 INFRABOTIC

Coin: [[INFRABOTIC-ef3023b9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 138/106=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +274% (need +50..+300), 1h +819% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.71 (need >=0.82)
- [[Rule F3]] PASS: liq $30,574 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 138/106=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.266%, 30m change -0.266%, first touch neither, hypothetical exit F6_TIME -2.241% → LOSS
