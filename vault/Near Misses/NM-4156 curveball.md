---
near_miss: "NM-4156"
symbol: "curveball"
contract: "0xdBC53c68789aAd0132632Cd5F6092EB94AC4fCc8"
detected_at: "2026-12-24T03:14:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/64=1.08 (need >=2)"
margin_diff: -0.922
margin_diff_pct: -46.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.227
max_drawdown_pct: 0.0
chg_30m_pct: 47.227
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.311
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4156 curveball

Coin: [[curveball-dbc5fcc8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/64=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $33,935 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/64=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.227%, max drawdown 0.0%, 30m change 47.227%, first touch TP, hypothetical exit TP 44.311% → WIN
