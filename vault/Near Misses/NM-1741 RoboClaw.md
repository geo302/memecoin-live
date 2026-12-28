---
near_miss: "NM-1741"
symbol: "RoboClaw"
contract: "0x66Bdf3fab6C83275F23253c90443365279380ba3"
detected_at: "2026-12-18T08:15:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.448
margin_diff_pct: -54.63
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 252.665
max_drawdown_pct: 0.0
chg_30m_pct: 209.583
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.577
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1741 RoboClaw

Coin: [[RoboClaw-66bd0ba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $31,216 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/26=2.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 252.665%, max drawdown 0.0%, 30m change 209.583%, first touch TP, hypothetical exit TP 59.577% → WIN
