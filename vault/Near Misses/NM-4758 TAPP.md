---
near_miss: "NM-4758"
symbol: "TAPP"
contract: "0x460f6b0081356040da12B0544d1672B601a1a151"
detected_at: "2026-12-25T15:19:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/51=1.35 (need >=2)"
margin_diff: -0.647
margin_diff_pct: -32.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.62
max_drawdown_pct: 0.0
chg_30m_pct: 40.62
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.786
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4758 TAPP

Coin: [[TAPP-460fa151]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/51=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $40,642 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/51=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.62%, max drawdown 0.0%, 30m change 40.62%, first touch TP, hypothetical exit TP 33.786% → WIN
