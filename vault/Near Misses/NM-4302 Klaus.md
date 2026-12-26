---
near_miss: "NM-4302"
symbol: "Klaus"
contract: "0xA5294A430fd0E712f59F11A861d0B8BcF649f5e6"
detected_at: "2026-12-24T11:04:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/63=1.08 (need >=2)"
margin_diff: -0.921
margin_diff_pct: -46.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.151
max_drawdown_pct: 0.0
chg_30m_pct: 30.151
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.574
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4302 Klaus

Coin: [[Klaus-a529f5e6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/63=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $37,187 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/63=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.151%, max drawdown 0.0%, 30m change 30.151%, first touch TP, hypothetical exit TP 27.574% → WIN
