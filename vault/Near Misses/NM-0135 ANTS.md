---
near_miss: "NM-0135"
symbol: "ANTS"
contract: "0x25157582E96bc70344B92c402e29f5196e1C47d9"
detected_at: "2026-12-04T14:09:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1490/1861=0.80 (need >=2)"
margin_diff: -1.199
margin_diff_pct: -59.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.39
max_drawdown_pct: -43.916
chg_30m_pct: -36.929
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.711
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0135 ANTS

Coin: [[ANTS-251547d9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1490/1861=0.80 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +53.26% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 9.02 (need >=0.82)
- [[Rule F3]] PASS: liq $91,249 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1490/1861=0.80 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 2.8%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 15.39%, max drawdown -43.916%, 30m change -36.929%, first touch SL, hypothetical exit BREAKEVEN 0.711% → WIN
