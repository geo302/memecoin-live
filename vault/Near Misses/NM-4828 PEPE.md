---
near_miss: "NM-4828"
symbol: "PEPE++"
contract: "0xF71B5c205522Bf7FE4c2702Bd7FeC2363Ffe5EB4"
detected_at: "2026-12-25T19:33:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/63=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.56
max_drawdown_pct: 0.0
chg_30m_pct: 43.56
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.614
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4828 PEPE

Coin: [[PEPE-f71b5eb4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/63=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $39,649 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/63=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 43.56%, max drawdown 0.0%, 30m change 43.56%, first touch TP, hypothetical exit TP 22.614% → WIN
