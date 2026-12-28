---
near_miss: "NM-0591"
symbol: "BRUME"
contract: "0xc5d1ff495856E8140Bc4ceFd57413E00dE833983"
detected_at: "2026-12-13T06:12:53-05:00"
failed_check: "F1"
failed_detail: "5m +442% (need +50..+300), 1h +442% (need <= +3500)"
margin_diff: 142.0
margin_diff_pct: 47.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.696
max_drawdown_pct: -0.024
chg_30m_pct: 16.696
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.385
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0591 BRUME

Coin: [[BRUME-c5d13983]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +442% (need +50..+300), 1h +442% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +442% (need +50..+300), 1h +442% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $22,321 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/26=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.696%, max drawdown -0.024%, 30m change 16.696%, first touch neither, hypothetical exit TIME_30M 14.385% → WIN
