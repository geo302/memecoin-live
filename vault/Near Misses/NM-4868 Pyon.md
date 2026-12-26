---
near_miss: "NM-4868"
symbol: "Pyon"
contract: "0x1D3336b7f88Ea0146781F9C561c2791f30C9b908"
detected_at: "2026-12-25T21:28:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 53/45=1.18 (need >=2)"
margin_diff: -0.822
margin_diff_pct: -41.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.177
max_drawdown_pct: 0.0
chg_30m_pct: 56.631
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.438
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4868 Pyon

Coin: [[Pyon-1d33b908]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 53/45=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +120% (need +50..+300), 1h +120% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,403 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 53/45=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 64.177%, max drawdown 0.0%, 30m change 56.631%, first touch TP, hypothetical exit TP 25.438% → WIN
