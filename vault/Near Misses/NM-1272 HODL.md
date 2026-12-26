---
near_miss: "NM-1272"
symbol: "HODL"
contract: "0xA5affF9E226baC52dA8202d5398C181EC55e10cE"
detected_at: "2026-12-17T01:30:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/70=1.04 (need >=2)"
margin_diff: -0.957
margin_diff_pct: -47.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 66.182
max_drawdown_pct: 0.0
chg_30m_pct: 66.182
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 62.891
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1272 HODL

Coin: [[HODL-a5af10ce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/70=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $30,480 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/70=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 66.182%, max drawdown 0.0%, 30m change 66.182%, first touch TP, hypothetical exit TP 62.891% → WIN
