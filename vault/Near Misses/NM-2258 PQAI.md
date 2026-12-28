---
near_miss: "NM-2258"
symbol: "PQAI"
contract: "0x3e4b0eBFe07bf9D5F2272721c09F750f59443fE8"
detected_at: "2026-12-19T09:44:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 104/87=1.20 (need >=2)"
margin_diff: -0.805
margin_diff_pct: -40.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.856
max_drawdown_pct: 0.0
chg_30m_pct: 7.856
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.721
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2258 PQAI

Coin: [[PQAI-3e4b3fe8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 104/87=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $40,930 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 104/87=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.856%, max drawdown 0.0%, 30m change 7.856%, first touch neither, hypothetical exit F6_TIME 5.721% → WIN
