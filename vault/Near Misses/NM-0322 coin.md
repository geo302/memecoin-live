---
near_miss: "NM-0322"
symbol: "你好"
contract: "0xA8919c8e3d9b330C741c46a66012f319A5b8E777"
detected_at: "2026-12-09T08:45:25-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.199
margin_diff_pct: -24.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.9
max_drawdown_pct: 0.0
chg_30m_pct: 2.9
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.862
hypothetical_outcome: "WIN"
smart_wallet_count: 52
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0322 coin

Coin: [[coin-a891e777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +79.53% (need +50..+300), 1h +260% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $22,516 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 96/45=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 2.9%, max drawdown 0.0%, 30m change 2.9%, first touch neither, hypothetical exit F6_TIME 0.862% → WIN
