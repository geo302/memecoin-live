---
near_miss: "NM-4317"
symbol: "Jesus"
contract: "0xaD1fb27E90eB4A2B45F50aee2238512d549FfF81"
detected_at: "2026-12-24T12:13:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/62=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.81
max_drawdown_pct: 0.0
chg_30m_pct: 24.81
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.338
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4317 Jesus

Coin: [[Jesus-ad1fff81]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/62=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $38,713 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/62=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.81%, max drawdown 0.0%, 30m change 24.81%, first touch TP, hypothetical exit TP 22.338% → WIN
