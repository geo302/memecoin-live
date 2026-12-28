---
near_miss: "NM-1085"
symbol: "RiskOn"
contract: "0x01Db6DcdFbfF36ADF3062Ce04EcDE4d2B2b1328e"
detected_at: "2026-12-16T11:00:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/82=1.11 (need >=2)"
margin_diff: -0.89
margin_diff_pct: -44.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.402
max_drawdown_pct: 0.0
chg_30m_pct: 9.402
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.236
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1085 RiskOn

Coin: [[RiskOn-01db328e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/82=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $34,294 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/82=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.402%, max drawdown 0.0%, 30m change 9.402%, first touch neither, hypothetical exit F6_TIME 7.236% → WIN
