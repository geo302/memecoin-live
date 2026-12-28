---
near_miss: "NM-2408"
symbol: "INSTAR"
contract: "0x48C0bC8694d9dc86ad40111a474a895F325D5999"
detected_at: "2026-12-19T17:39:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/70=1.10 (need >=2)"
margin_diff: -0.9
margin_diff_pct: -45.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.972
max_drawdown_pct: 0.0
chg_30m_pct: 20.972
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.577
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2408 INSTAR

Coin: [[INSTAR-48c05999]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/70=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,011 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/70=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.972%, max drawdown 0.0%, 30m change 20.972%, first touch neither, hypothetical exit TIME_30M 18.577% → WIN
