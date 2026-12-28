---
near_miss: "NM-2940"
symbol: "BASEDUCK"
contract: "0xe177C84d6EDBE56AF9B6c53d6561a9452AD8fb07"
detected_at: "2026-12-20T21:13:20-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.36 (need >=0.82)"
margin_diff: -0.462
margin_diff_pct: -56.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 490.194
max_drawdown_pct: 0.0
chg_30m_pct: 490.194
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.0
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2940 BASEDUCK

Coin: [[BASEDUCK-e177fb07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.36 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.36 (need >=0.82)
- [[Rule F3]] PASS: liq $29,614 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/16=3.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 490.194%, max drawdown 0.0%, 30m change 490.194%, first touch TP, hypothetical exit TP 47.0% → WIN
