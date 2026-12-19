---
near_miss: "NM-2134"
symbol: "Collective"
contract: "0xEE0FF7494F2827C30ca8646498D8186C17d1C834"
detected_at: "2026-12-19T04:14:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/64=1.09 (need >=2)"
margin_diff: -0.906
margin_diff_pct: -45.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.751
max_drawdown_pct: 0.0
chg_30m_pct: 45.751
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.887
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2134 Collective

Coin: [[Collective-ee0fc834]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/64=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,440 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/64=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.751%, max drawdown 0.0%, 30m change 45.751%, first touch TP, hypothetical exit TP 31.887% → WIN
