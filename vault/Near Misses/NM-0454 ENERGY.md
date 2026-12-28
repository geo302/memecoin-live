---
near_miss: "NM-0454"
symbol: "ENERGY"
contract: "0xB200000000000000000000F15cA92bA4040Af8D0"
detected_at: "2026-12-12T06:58:30-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.26 (need >=0.82)"
margin_diff: -0.559
margin_diff_pct: -68.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 193.444
max_drawdown_pct: 0.0
chg_30m_pct: 188.835
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.676
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0454 ENERGY

Coin: [[ENERGY-b200f8d0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.26 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +110% (need +50..+300), 1h +110% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.26 (need >=0.82)
- [[Rule F3]] PASS: liq $27,844 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 31/11=2.82 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 193.444%, max drawdown 0.0%, 30m change 188.835%, first touch TP, hypothetical exit TP 22.676% → WIN
