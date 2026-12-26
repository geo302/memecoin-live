---
near_miss: "NM-0748"
symbol: "BRIEFED"
contract: "0xd2229d08d1E73ECbC57593BAA0a0f0ea7Eb7C788"
detected_at: "2026-12-15T07:10:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/81=1.02 (need >=2)"
margin_diff: -0.975
margin_diff_pct: -48.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.151
max_drawdown_pct: 0.0
chg_30m_pct: 22.151
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.733
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0748 BRIEFED

Coin: [[BRIEFED-d222c788]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/81=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $32,412 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/81=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.151%, max drawdown 0.0%, 30m change 22.151%, first touch TP, hypothetical exit TP 19.733% → WIN
