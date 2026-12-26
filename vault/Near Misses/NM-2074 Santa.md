---
near_miss: "NM-2074"
symbol: "Santa"
contract: "0xaEE81e3945eAfd5964f7d07a515221064A57DC6d"
detected_at: "2026-12-19T01:13:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/65=1.09 (need >=2)"
margin_diff: -0.908
margin_diff_pct: -45.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.597
max_drawdown_pct: 0.0
chg_30m_pct: 28.542
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.793
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2074 Santa

Coin: [[Santa-aee8dc6d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/65=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $36,827 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/65=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.597%, max drawdown 0.0%, 30m change 28.542%, first touch TP, hypothetical exit TP 38.793% → WIN
