---
near_miss: "NM-1621"
symbol: "Coinmas"
contract: "0xF4b449909D5F32E05983EcADDE61b4dEDDFb9537"
detected_at: "2026-12-17T23:19:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/60=1.13 (need >=2)"
margin_diff: -0.867
margin_diff_pct: -43.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.822
max_drawdown_pct: -8.269
chg_30m_pct: 44.822
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.954
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1621 Coinmas

Coin: [[Coinmas-f4b49537]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/60=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $33,369 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/60=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.822%, max drawdown -8.269%, 30m change 44.822%, first touch TP, hypothetical exit TP 41.954% → WIN
