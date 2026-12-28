---
near_miss: "NM-1535"
symbol: "katakana"
contract: "0x421B59BCebF0Fb48d070237ae41F83493fb97004"
detected_at: "2026-12-17T17:21:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/56=1.21 (need >=2)"
margin_diff: -0.786
margin_diff_pct: -39.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.431
max_drawdown_pct: 0.0
chg_30m_pct: 33.678
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 51.373
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1535 katakana

Coin: [[katakana-421b7004]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/56=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $34,708 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/56=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.431%, max drawdown 0.0%, 30m change 33.678%, first touch TP, hypothetical exit TP 51.373% → WIN
