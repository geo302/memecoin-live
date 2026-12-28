---
near_miss: "NM-1023"
symbol: "dumsday"
contract: "0x7DC900b31C87F9f70c81BC4E6CA6222554aDCA6a"
detected_at: "2026-12-16T05:14:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/57=1.28 (need >=2)"
margin_diff: -0.719
margin_diff_pct: -35.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.724
max_drawdown_pct: 0.0
chg_30m_pct: 22.724
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.294
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1023 dumsday

Coin: [[dumsday-7dc9ca6a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/57=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $32,861 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/57=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.724%, max drawdown 0.0%, 30m change 22.724%, first touch TP, hypothetical exit TP 20.294% → WIN
