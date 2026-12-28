---
near_miss: "NM-4204"
symbol: "PAIR"
contract: "0x1652368C8F6EA03Bbef9058CA4C032456523Acf3"
detected_at: "2026-12-24T05:36:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/66=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.851
max_drawdown_pct: 0.0
chg_30m_pct: 28.851
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.3
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4204 PAIR

Coin: [[PAIR-1652acf3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/66=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] PASS: liq $38,012 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/66=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.851%, max drawdown 0.0%, 30m change 28.851%, first touch TP, hypothetical exit TP 26.3% → WIN
