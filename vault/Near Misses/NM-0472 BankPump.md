---
near_miss: "NM-0472"
symbol: "BankPump"
contract: "0xe32E72522d0D93f028489320b194B012F795DD89"
detected_at: "2026-12-12T11:43:29-05:00"
failed_check: "F1"
failed_detail: "5m +353% (need +50..+300), 1h +353% (need <= +3500)"
margin_diff: 53.0
margin_diff_pct: 17.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.859
max_drawdown_pct: 0.0
chg_30m_pct: 18.217
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.228
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0472 BankPump

Coin: [[BankPump-e32edd89]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +353% (need +50..+300), 1h +353% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +353% (need +50..+300), 1h +353% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $20,342 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/24=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.859%, max drawdown 0.0%, 30m change 18.217%, first touch TP, hypothetical exit TP 30.228% → WIN
