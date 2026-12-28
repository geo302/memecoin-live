---
near_miss: "NM-2629"
symbol: "DOGE"
contract: "0x43C994078c7497086D572c6304e6bb5431aB7553"
detected_at: "2026-12-20T05:11:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/87=1.05 (need >=2)"
margin_diff: -0.954
margin_diff_pct: -47.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.06
max_drawdown_pct: 0.0
chg_30m_pct: 15.06
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.782
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2629 DOGE

Coin: [[DOGE-43c97553]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/87=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $39,342 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/87=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.06%, max drawdown 0.0%, 30m change 15.06%, first touch neither, hypothetical exit TIME_30M 12.782% → WIN
