---
near_miss: "NM-1916"
symbol: "TRD"
contract: "0x40af42B22c9611E902723E157432eA2B6817c098"
detected_at: "2026-12-18T17:17:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/65=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.009
max_drawdown_pct: 0.0
chg_30m_pct: 4.009
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.95
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1916 TRD

Coin: [[TRD-40afc098]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/65=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $40,028 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/65=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.009%, max drawdown 0.0%, 30m change 4.009%, first touch neither, hypothetical exit F6_TIME 1.95% → WIN
