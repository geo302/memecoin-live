---
near_miss: "NM-0656"
symbol: "MEH"
contract: "0xE63626FbF845cC7Cf3Fc9BA14D1c480FBC4ecb07"
detected_at: "2026-12-13T19:43:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/53=1.64 (need >=2)"
margin_diff: -0.358
margin_diff_pct: -17.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.531
max_drawdown_pct: -1.636
chg_30m_pct: 41.982
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.455
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0656 MEH

Coin: [[MEH-e636cb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/53=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +71.27% (need +50..+300), 1h +127% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $29,787 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/53=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.531%, max drawdown -1.636%, 30m change 41.982%, first touch TP, hypothetical exit TP 26.455% → WIN
