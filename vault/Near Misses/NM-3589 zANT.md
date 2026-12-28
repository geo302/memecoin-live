---
near_miss: "NM-3589"
symbol: "zANT"
contract: "0xe2D91e2bf0354D217945AbA20A355487cc2F273b"
detected_at: "2026-12-22T16:13:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/61=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.067
max_drawdown_pct: 0.0
chg_30m_pct: 24.067
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.611
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3589 zANT

Coin: [[zANT-e2d9273b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/61=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,103 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/61=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.067%, max drawdown 0.0%, 30m change 24.067%, first touch TP, hypothetical exit TP 21.611% → WIN
