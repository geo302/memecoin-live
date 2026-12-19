---
near_miss: "NM-1680"
symbol: "qChat"
contract: "0x2cfBB64e7bBEFfE8Aa962Ee8e6160e7902Ee0219"
detected_at: "2026-12-18T03:52:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/68=1.29 (need >=2)"
margin_diff: -0.706
margin_diff_pct: -35.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.059
max_drawdown_pct: 0.0
chg_30m_pct: 3.059
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.018
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1680 qChat

Coin: [[qChat-2cfb0219]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/68=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $37,193 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/68=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.059%, max drawdown 0.0%, 30m change 3.059%, first touch neither, hypothetical exit F6_TIME 1.018% → WIN
