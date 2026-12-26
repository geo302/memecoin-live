---
near_miss: "NM-3623"
symbol: "IRONWOOD"
contract: "0xB0371712a82C139EcDFf90104C80a925B8B589BA"
detected_at: "2026-12-22T18:14:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/43=1.42 (need >=2)"
margin_diff: -0.581
margin_diff_pct: -29.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.852
max_drawdown_pct: 0.0
chg_30m_pct: 22.852
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.419
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3623 IRONWOOD

Coin: [[IRONWOOD-b03789ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/43=1.42 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,652 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/43=1.42 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.852%, max drawdown 0.0%, 30m change 22.852%, first touch TP, hypothetical exit TP 20.419% → WIN
