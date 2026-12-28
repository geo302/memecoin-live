---
near_miss: "NM-2167"
symbol: "donk"
contract: "0x796a97A5E6ee7F5c2534E258Cc9E815D01a2F317"
detected_at: "2026-12-19T05:40:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/58=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.208
max_drawdown_pct: 0.0
chg_30m_pct: 53.208
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.08
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2167 donk

Coin: [[donk-796af317]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/58=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $36,147 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/58=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.208%, max drawdown 0.0%, 30m change 53.208%, first touch TP, hypothetical exit TP 19.08% → WIN
