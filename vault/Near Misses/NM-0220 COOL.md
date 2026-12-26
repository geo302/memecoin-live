---
near_miss: "NM-0220"
symbol: "COOL"
contract: "0xD60A9BB0556F12372a69440ef282FC6FbdF62777"
detected_at: "2026-12-07T19:03:32-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.218
margin_diff_pct: -26.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.804
max_drawdown_pct: 0.0
chg_30m_pct: 14.804
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.53
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0220 COOL

Coin: [[COOL-d60a2777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +268% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $22,173 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/41=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 14.804%, max drawdown 0.0%, 30m change 14.804%, first touch neither, hypothetical exit TIME_30M 12.53% → WIN
