---
near_miss: "NM-3419"
symbol: "PILLY"
contract: "0x8a57ba45b7451bA6b75Ede734a1f80a99F037fEf"
detected_at: "2026-12-22T05:13:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/67=1.31 (need >=2)"
margin_diff: -0.687
margin_diff_pct: -34.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.635
max_drawdown_pct: 0.0
chg_30m_pct: 26.635
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.127
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3419 PILLY

Coin: [[PILLY-8a577fef]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/67=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +244% (need +50..+300), 1h +244% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $40,926 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/67=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.635%, max drawdown 0.0%, 30m change 26.635%, first touch TP, hypothetical exit TP 24.127% → WIN
