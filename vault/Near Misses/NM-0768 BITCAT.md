---
near_miss: "NM-0768"
symbol: "BITCAT"
contract: "0x85A274785e91c428F28B44c47A99CECc27fe5c52"
detected_at: "2026-12-15T09:02:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/83=1.07 (need >=2)"
margin_diff: -0.928
margin_diff_pct: -46.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.407
max_drawdown_pct: 0.0
chg_30m_pct: 16.074
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.776
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0768 BITCAT

Coin: [[BITCAT-85a25c52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/83=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $33,679 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/83=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.407%, max drawdown 0.0%, 30m change 16.074%, first touch neither, hypothetical exit TIME_30M 13.776% → WIN
