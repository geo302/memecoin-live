---
near_miss: "NM-0218"
symbol: "COOL"
contract: "0xC4fF284b27C79221390ACD01c3247CFbE5713777"
detected_at: "2026-12-07T18:43:03-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.214
margin_diff_pct: -26.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.194
max_drawdown_pct: 0.0
chg_30m_pct: 14.194
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.933
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0218 COOL

Coin: [[COOL-c4ff3777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $21,628 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/41=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 14.194%, max drawdown 0.0%, 30m change 14.194%, first touch neither, hypothetical exit TIME_30M 11.933% → WIN
