---
near_miss: "NM-2949"
symbol: "BASEDUCK"
contract: "0xe177C84d6EDBE56AF9B6c53d6561a9452AD8fb07"
detected_at: "2026-12-20T21:44:08-05:00"
failed_check: "F1"
failed_detail: "5m +49.8% (need +50..+300), 1h +1115% (need <= +3500)"
margin_diff: -0.2
margin_diff_pct: -0.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.727
max_drawdown_pct: -45.601
chg_30m_pct: -41.47
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.317
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-2949 BASEDUCK

Coin: [[BASEDUCK-e177fb07]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +49.8% (need +50..+300), 1h +1115% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +49.8% (need +50..+300), 1h +1115% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.51 (need >=0.82)
- [[Rule F3]] PASS: liq $90,835 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 690/332=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 21.727%, max drawdown -45.601%, 30m change -41.47%, first touch TP, hypothetical exit TP 19.317% → WIN
