---
near_miss: "NM-3983"
symbol: "GPRO"
contract: "0xA80223cE8cBB8861Ed4cc977c08606ed46c37DcB"
detected_at: "2026-12-23T17:04:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 51/46=1.11 (need >=2)"
margin_diff: -0.891
margin_diff_pct: -44.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 80.887
max_drawdown_pct: 0.0
chg_30m_pct: 80.887
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 49.401
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3983 GPRO

Coin: [[GPRO-a8027dcb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 51/46=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +117% (need +50..+300), 1h +117% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $33,735 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 51/46=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 80.887%, max drawdown 0.0%, 30m change 80.887%, first touch TP, hypothetical exit TP 49.401% → WIN
