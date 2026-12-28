---
near_miss: "NM-1044"
symbol: "TITS"
contract: "0x15d807Dfd131a21103E5422c453947D459f694f6"
detected_at: "2026-12-16T06:44:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/72=1.32 (need >=2)"
margin_diff: -0.681
margin_diff_pct: -34.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.318
max_drawdown_pct: 0.0
chg_30m_pct: 25.318
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.837
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1044 TITS

Coin: [[TITS-15d894f6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/72=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $35,143 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/72=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.318%, max drawdown 0.0%, 30m change 25.318%, first touch TP, hypothetical exit TP 22.837% → WIN
