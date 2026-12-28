---
near_miss: "NM-0175"
symbol: "WILBUR"
contract: "0x50046e35fce779B93Faeb133d989d06022Ad5777"
detected_at: "2026-12-06T06:24:11-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.203
margin_diff_pct: -24.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.815
max_drawdown_pct: 0.0
chg_30m_pct: 7.815
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.68
hypothetical_outcome: "WIN"
smart_wallet_count: 53
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0175 WILBUR

Coin: [[WILBUR-50045777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +104% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,031 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 94/44=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.815%, max drawdown 0.0%, 30m change 7.815%, first touch neither, hypothetical exit F6_TIME 5.68% → WIN
