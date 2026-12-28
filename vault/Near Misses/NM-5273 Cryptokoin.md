---
near_miss: "NM-5273"
symbol: "Cryptokoin"
contract: "0x46eD8a583E920913614526520758c4F9542df121"
detected_at: "2026-12-26T19:29:05-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.169
margin_diff_pct: -20.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.14
max_drawdown_pct: 0.0
chg_30m_pct: 40.474
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.334
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5273 Cryptokoin

Coin: [[Cryptokoin-46edf121]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +134% (need +50..+300), 1h +134% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $36,372 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 71/31=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 55.14%, max drawdown 0.0%, 30m change 40.474%, first touch TP, hypothetical exit TP 27.334% → WIN
