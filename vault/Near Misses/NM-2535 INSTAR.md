---
near_miss: "NM-2535"
symbol: "INSTAR"
contract: "0xDF927d748F9a734Bc2336F7d604e330DB55161eC"
detected_at: "2026-12-20T00:20:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/70=1.06 (need >=2)"
margin_diff: -0.943
margin_diff_pct: -47.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.237
max_drawdown_pct: 0.0
chg_30m_pct: 26.237
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.738
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2535 INSTAR

Coin: [[INSTAR-df9261ec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/70=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $36,992 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/70=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.237%, max drawdown 0.0%, 30m change 26.237%, first touch TP, hypothetical exit TP 23.738% → WIN
