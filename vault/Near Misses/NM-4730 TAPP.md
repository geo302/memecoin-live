---
near_miss: "NM-4730"
symbol: "TAPP"
contract: "0x1370BBF1525b8879d4c9302AB452789E4788D44B"
detected_at: "2026-12-25T13:39:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/57=1.18 (need >=2)"
margin_diff: -0.825
margin_diff_pct: -41.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.457
max_drawdown_pct: 0.0
chg_30m_pct: 41.457
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.15
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4730 TAPP

Coin: [[TAPP-1370d44b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/57=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,334 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/57=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.457%, max drawdown 0.0%, 30m change 41.457%, first touch TP, hypothetical exit TP 22.15% → WIN
