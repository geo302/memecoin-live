---
near_miss: "NM-1600"
symbol: "HAMI"
contract: "0x1F1E1FBDcab2e39FcdFc3b65BC1d450ca97526d4"
detected_at: "2026-12-17T21:34:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/64=1.17 (need >=2)"
margin_diff: -0.828
margin_diff_pct: -41.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.957
max_drawdown_pct: 0.0
chg_30m_pct: 22.957
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.522
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1600 HAMI

Coin: [[HAMI-1f1e26d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/64=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $36,367 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/64=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.957%, max drawdown 0.0%, 30m change 22.957%, first touch TP, hypothetical exit TP 20.522% → WIN
