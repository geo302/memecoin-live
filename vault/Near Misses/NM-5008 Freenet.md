---
near_miss: "NM-5008"
symbol: "Freenet"
contract: "0x9439EA5D9ECE946749dA1ad2a3030fcE9539a892"
detected_at: "2026-12-26T04:52:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 102/71=1.44 (need >=2)"
margin_diff: -0.563
margin_diff_pct: -28.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.315
max_drawdown_pct: 0.0
chg_30m_pct: 17.315
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.992
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5008 Freenet

Coin: [[Freenet-9439a892]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 102/71=1.44 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +250% (need +50..+300), 1h +250% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $43,935 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 102/71=1.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.315%, max drawdown 0.0%, 30m change 17.315%, first touch neither, hypothetical exit TIME_30M 14.992% → WIN
