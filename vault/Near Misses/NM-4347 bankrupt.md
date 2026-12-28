---
near_miss: "NM-4347"
symbol: "bankrupt"
contract: "0x23dE271627B377fC8956ec0729539Fa1f8dc5741"
detected_at: "2026-12-24T14:00:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/66=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.291
max_drawdown_pct: 0.0
chg_30m_pct: 12.584
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.355
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4347 bankrupt

Coin: [[bankrupt-23de5741]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/66=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +259% (need +50..+300), 1h +259% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $43,999 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/66=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.291%, max drawdown 0.0%, 30m change 12.584%, first touch neither, hypothetical exit TIME_30M 10.355% → WIN
