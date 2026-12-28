---
near_miss: "NM-4731"
symbol: "TAPP"
contract: "0x0fEae178e23d060697156A3A87fCB9220DcbD44d"
detected_at: "2026-12-25T13:43:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/69=1.01 (need >=2)"
margin_diff: -0.986
margin_diff_pct: -49.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.177
max_drawdown_pct: 0.0
chg_30m_pct: 30.177
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.599
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4731 TAPP

Coin: [[TAPP-0fead44d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/69=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $37,304 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/69=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.177%, max drawdown 0.0%, 30m change 30.177%, first touch TP, hypothetical exit TP 27.599% → WIN
