---
near_miss: "NM-2811"
symbol: "AUTONOMOUS"
contract: "0x6479F7C3e76111bE3298ddFd1Ed63cC676d98f65"
detected_at: "2026-12-20T14:19:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/45=1.27 (need >=2)"
margin_diff: -0.733
margin_diff_pct: -36.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.836
max_drawdown_pct: 0.0
chg_30m_pct: 52.836
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 49.81
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2811 AUTONOMOUS

Coin: [[AUTONOMOUS-64798f65]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/45=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +112% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $33,931 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/45=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 52.836%, max drawdown 0.0%, 30m change 52.836%, first touch TP, hypothetical exit TP 49.81% → WIN
