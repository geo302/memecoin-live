---
near_miss: "NM-2760"
symbol: "NISEAI"
contract: "0x3cC267D5b99f2CADdAD1C85647C82E1Bf257a39C"
detected_at: "2026-12-20T12:00:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/54=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.545
max_drawdown_pct: 0.0
chg_30m_pct: 25.48
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.96
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2760 NISEAI

Coin: [[NISEAI-3cc2a39c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/54=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $34,772 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/54=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.545%, max drawdown 0.0%, 30m change 25.48%, first touch TP, hypothetical exit TP 27.96% → WIN
