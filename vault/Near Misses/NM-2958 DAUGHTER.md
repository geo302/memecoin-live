---
near_miss: "NM-2958"
symbol: "DAUGHTER"
contract: "0xc051f7E60C4d2966b2e8a5e4fc439A24626e22Fc"
detected_at: "2026-12-20T22:19:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/58=1.26 (need >=2)"
margin_diff: -0.741
margin_diff_pct: -37.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.577
max_drawdown_pct: 0.0
chg_30m_pct: 37.933
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 51.516
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2958 DAUGHTER

Coin: [[DAUGHTER-c05122fc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/58=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $36,211 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/58=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.577%, max drawdown 0.0%, 30m change 37.933%, first touch TP, hypothetical exit TP 51.516% → WIN
