---
near_miss: "NM-2688"
symbol: "INSTAR"
contract: "0x788cFC748DE793ef53D99a1b19615916044f94d1"
detected_at: "2026-12-20T08:30:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/77=1.13 (need >=2)"
margin_diff: -0.87
margin_diff_pct: -43.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.469
max_drawdown_pct: 0.0
chg_30m_pct: 21.469
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.064
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2688 INSTAR

Coin: [[INSTAR-788c94d1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/77=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $40,930 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/77=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.469%, max drawdown 0.0%, 30m change 21.469%, first touch TP, hypothetical exit TP 19.064% → WIN
