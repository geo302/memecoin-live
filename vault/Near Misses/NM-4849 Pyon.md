---
near_miss: "NM-4849"
symbol: "Pyon"
contract: "0x2B62ce7F774dd706830d4cE7ae8032B8F3984164"
detected_at: "2026-12-25T20:32:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/46=1.30 (need >=2)"
margin_diff: -0.696
margin_diff_pct: -34.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.338
max_drawdown_pct: 0.0
chg_30m_pct: 42.338
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.649
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4849 Pyon

Coin: [[Pyon-2b624164]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/46=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $36,316 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/46=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.338%, max drawdown 0.0%, 30m change 42.338%, first touch TP, hypothetical exit TP 22.649% → WIN
