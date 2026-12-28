---
near_miss: "NM-1821"
symbol: "WALTER"
contract: "0xdaaB412Ac3A03877a3C1a08cF075826C76a31300"
detected_at: "2026-12-18T12:46:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/67=1.15 (need >=2)"
margin_diff: -0.851
margin_diff_pct: -42.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.018
max_drawdown_pct: -8.205
chg_30m_pct: 5.018
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.938
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1821 WALTER

Coin: [[WALTER-daab1300]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/67=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $39,107 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/67=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.018%, max drawdown -8.205%, 30m change 5.018%, first touch neither, hypothetical exit F6_TIME 2.938% → WIN
