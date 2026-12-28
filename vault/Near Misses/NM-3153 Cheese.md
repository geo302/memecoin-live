---
near_miss: "NM-3153"
symbol: "Cheese"
contract: "0xF05f27C93040154763d7B07cfa70104f36Be5207"
detected_at: "2026-12-21T12:44:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/75=1.24 (need >=2)"
margin_diff: -0.76
margin_diff_pct: -38.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.23
max_drawdown_pct: 0.0
chg_30m_pct: 22.23
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.809
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3153 Cheese

Coin: [[Cheese-f05f5207]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/75=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $36,891 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/75=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.23%, max drawdown 0.0%, 30m change 22.23%, first touch TP, hypothetical exit TP 19.809% → WIN
