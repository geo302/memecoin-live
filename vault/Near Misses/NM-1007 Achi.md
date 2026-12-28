---
near_miss: "NM-1007"
symbol: "Achi"
contract: "0xD254FA5ab8002971a9F32442B728DCb4AFbB8844"
detected_at: "2026-12-16T03:45:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/61=1.18 (need >=2)"
margin_diff: -0.82
margin_diff_pct: -41.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.13
max_drawdown_pct: 0.0
chg_30m_pct: 20.13
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.751
hypothetical_outcome: "WIN"
smart_wallet_count: 39
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1007 Achi

Coin: [[Achi-d2548844]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/61=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +137% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $32,029 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/61=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.13%, max drawdown 0.0%, 30m change 20.13%, first touch neither, hypothetical exit TIME_30M 17.751% → WIN
