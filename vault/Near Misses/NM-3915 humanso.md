---
near_miss: "NM-3915"
symbol: "humanso"
contract: "0x1418C5a69cC8Cf1bDAb0680475a67Ade06cA979A"
detected_at: "2026-12-23T12:43:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/71=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.984
max_drawdown_pct: 0.0
chg_30m_pct: 42.984
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.461
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3915 humanso

Coin: [[humanso-1418979a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/71=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.16 (need >=0.82)
- [[Rule F3]] PASS: liq $37,825 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/71=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.984%, max drawdown 0.0%, 30m change 42.984%, first touch TP, hypothetical exit TP 26.461% → WIN
