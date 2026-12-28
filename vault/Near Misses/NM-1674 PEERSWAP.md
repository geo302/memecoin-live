---
near_miss: "NM-1674"
symbol: "PEERSWAP"
contract: "0x138D242380e587ea1400368d34b12C3Ea9FE9e6a"
detected_at: "2026-12-18T03:24:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/74=1.18 (need >=2)"
margin_diff: -0.824
margin_diff_pct: -41.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.031
max_drawdown_pct: 0.0
chg_30m_pct: 14.031
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.773
hypothetical_outcome: "WIN"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1674 PEERSWAP

Coin: [[PEERSWAP-138d9e6a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/74=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,778 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/74=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.031%, max drawdown 0.0%, 30m change 14.031%, first touch neither, hypothetical exit TIME_30M 11.773% → WIN
