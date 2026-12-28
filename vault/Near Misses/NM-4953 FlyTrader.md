---
near_miss: "NM-4953"
symbol: "FlyTrader"
contract: "0xbef4ad32206F6661Df6087dfc04F3BA2479b896a"
detected_at: "2026-12-26T01:33:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/53=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 61.896
max_drawdown_pct: 0.0
chg_30m_pct: 45.677
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 58.69
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4953 FlyTrader

Coin: [[FlyTrader-bef4896a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/53=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,644 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/53=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 61.896%, max drawdown 0.0%, 30m change 45.677%, first touch TP, hypothetical exit TP 58.69% → WIN
