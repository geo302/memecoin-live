---
near_miss: "NM-3646"
symbol: "Sophistica"
contract: "0xa13E9448800aE0f91abfD878E3C43BdaB4435384"
detected_at: "2026-12-22T19:42:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/45=1.36 (need >=2)"
margin_diff: -0.644
margin_diff_pct: -32.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.939
max_drawdown_pct: 0.0
chg_30m_pct: 39.939
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.892
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3646 Sophistica

Coin: [[Sophistica-a13e5384]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/45=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,832 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/45=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.939%, max drawdown 0.0%, 30m change 39.939%, first touch TP, hypothetical exit TP 31.892% → WIN
