---
near_miss: "NM-4051"
symbol: "LEAR"
contract: "0x0009A0Bd5fA86cB10db42825384B8e512Fd1b8B1"
detected_at: "2026-12-23T21:33:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/61=1.21 (need >=2)"
margin_diff: -0.787
margin_diff_pct: -39.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.328
max_drawdown_pct: 0.0
chg_30m_pct: 26.328
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.826
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4051 LEAR

Coin: [[LEAR-0009b8b1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/61=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $40,637 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/61=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.328%, max drawdown 0.0%, 30m change 26.328%, first touch TP, hypothetical exit TP 23.826% → WIN
