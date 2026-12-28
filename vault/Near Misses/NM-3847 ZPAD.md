---
near_miss: "NM-3847"
symbol: "ZPAD"
contract: "0x53c7b513a6250E4dA1B99b15Ce9a923610ec253d"
detected_at: "2026-12-23T08:15:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/63=1.17 (need >=2)"
margin_diff: -0.825
margin_diff_pct: -41.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.367
max_drawdown_pct: 0.0
chg_30m_pct: 22.367
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.944
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3847 ZPAD

Coin: [[ZPAD-53c7253d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/63=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $36,575 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/63=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.367%, max drawdown 0.0%, 30m change 22.367%, first touch TP, hypothetical exit TP 19.944% → WIN
