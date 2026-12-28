---
near_miss: "NM-2200"
symbol: "INUTILITY"
contract: "0x3f6C594B35f0aD0c65CDf8D1179D60EC1a5185f5"
detected_at: "2026-12-19T07:14:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/81=1.05 (need >=2)"
margin_diff: -0.951
margin_diff_pct: -47.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.917
max_drawdown_pct: 0.0
chg_30m_pct: 17.917
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.582
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2200 INUTILITY

Coin: [[INUTILITY-3f6c85f5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/81=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $40,971 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/81=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.917%, max drawdown 0.0%, 30m change 17.917%, first touch neither, hypothetical exit TIME_30M 15.582% → WIN
