---
near_miss: "NM-1730"
symbol: "EARTH"
contract: "0xD5f5ABA1D7E97152fbf2D049CfBDe7182A6Ac368"
detected_at: "2026-12-18T07:36:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/57=1.67 (need >=2)"
margin_diff: -0.333
margin_diff_pct: -16.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.843
chg_30m_pct: -1.843
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.787
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1730 EARTH

Coin: [[EARTH-d5f5c368]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/57=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +615% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.52 (need >=0.82)
- [[Rule F3]] PASS: liq $25,004 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/57=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.843%, 30m change -1.843%, first touch neither, hypothetical exit F6_TIME -3.787% → LOSS
