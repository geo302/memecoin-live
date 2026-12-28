---
near_miss: "NM-3912"
symbol: "humanso"
contract: "0x32626965Db8C62e119a87A36d9Feaa8e080D17DA"
detected_at: "2026-12-23T12:30:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/67=1.13 (need >=2)"
margin_diff: -0.866
margin_diff_pct: -43.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.58
max_drawdown_pct: 0.0
chg_30m_pct: 19.58
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.212
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3912 humanso

Coin: [[humanso-326217da]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/67=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.16 (need >=0.82)
- [[Rule F3]] PASS: liq $37,157 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/67=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.58%, max drawdown 0.0%, 30m change 19.58%, first touch neither, hypothetical exit TIME_30M 17.212% → WIN
