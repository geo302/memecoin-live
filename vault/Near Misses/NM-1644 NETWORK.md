---
near_miss: "NM-1644"
symbol: "NETWORK"
contract: "0x08CbDbb64517b7D03Ef54a6Fdd36fFd884097e89"
detected_at: "2026-12-18T01:14:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/69=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.516
max_drawdown_pct: -6.14
chg_30m_pct: 10.516
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.328
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1644 NETWORK

Coin: [[NETWORK-08cb7e89]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/69=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $36,321 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/69=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 10.516%, max drawdown -6.14%, 30m change 10.516%, first touch neither, hypothetical exit F6_TIME 8.328% → WIN
