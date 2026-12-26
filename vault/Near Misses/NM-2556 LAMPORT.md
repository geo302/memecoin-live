---
near_miss: "NM-2556"
symbol: "LAMPORT"
contract: "0x02585210797aA09Ae89253000ca6b87c1bDDF692"
detected_at: "2026-12-20T01:23:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/58=1.21 (need >=2)"
margin_diff: -0.793
margin_diff_pct: -39.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.929
max_drawdown_pct: 0.0
chg_30m_pct: 43.142
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 49.901
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2556 LAMPORT

Coin: [[LAMPORT-0258f692]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/58=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $37,457 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/58=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 52.929%, max drawdown 0.0%, 30m change 43.142%, first touch TP, hypothetical exit TP 49.901% → WIN
