---
near_miss: "NM-1648"
symbol: "Decider"
contract: "0xd9706bF2c8F6693542D9e2f9ec3B1533DA6c4454"
detected_at: "2026-12-18T01:30:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/62=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.603
max_drawdown_pct: 0.0
chg_30m_pct: 22.603
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.175
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1648 Decider

Coin: [[Decider-d9704454]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/62=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,843 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/62=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.603%, max drawdown 0.0%, 30m change 22.603%, first touch TP, hypothetical exit TP 20.175% → WIN
