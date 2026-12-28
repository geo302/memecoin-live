---
near_miss: "NM-4924"
symbol: "NEWEDEN"
contract: "0xe7990d3b8e4A5732E611298B7B2399C30E2ADBa3"
detected_at: "2026-12-26T00:07:05-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.25 (need >=0.82)"
margin_diff: -0.572
margin_diff_pct: -69.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 82.353
max_drawdown_pct: -33.4
chg_30m_pct: 48.529
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 65.891
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4924 NEWEDEN

Coin: [[NEWEDEN-e799dba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.25 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.25 (need >=0.82)
- [[Rule F3]] PASS: liq $30,504 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/3=18.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 82.353%, max drawdown -33.4%, 30m change 48.529%, first touch TP, hypothetical exit TP 65.891% → WIN
