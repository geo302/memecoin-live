---
near_miss: "NM-1656"
symbol: "NETWORK"
contract: "0x42C3afA4f287B65F49d97b59C2256E0c233B7f23"
detected_at: "2026-12-18T02:11:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/63=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.63
max_drawdown_pct: 0.0
chg_30m_pct: 43.63
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.734
hypothetical_outcome: "WIN"
smart_wallet_count: 7
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1656 NETWORK

Coin: [[NETWORK-42c37f23]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/63=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,138 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/63=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.63%, max drawdown 0.0%, 30m change 43.63%, first touch TP, hypothetical exit TP 33.734% → WIN
