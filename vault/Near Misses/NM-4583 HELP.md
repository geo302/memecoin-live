---
near_miss: "NM-4583"
symbol: "HELP"
contract: "0x723c08901B83Ae17E1Fb3bc25884A0c21E99A635"
detected_at: "2026-12-25T03:25:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/58=1.29 (need >=2)"
margin_diff: -0.707
margin_diff_pct: -35.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.911
max_drawdown_pct: 0.0
chg_30m_pct: 38.911
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.16
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4583 HELP

Coin: [[HELP-723ca635]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/58=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $43,607 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/58=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.911%, max drawdown 0.0%, 30m change 38.911%, first touch TP, hypothetical exit TP 36.16% → WIN
