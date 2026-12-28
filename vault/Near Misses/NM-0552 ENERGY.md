---
near_miss: "NM-0552"
symbol: "ENERGY"
contract: "0xB200000000000000000000395d430118dF9100F8"
detected_at: "2026-12-12T23:30:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 328/220=1.49 (need >=2)"
margin_diff: -0.509
margin_diff_pct: -25.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 68.12
max_drawdown_pct: 0.0
chg_30m_pct: 41.851
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.306
hypothetical_outcome: "WIN"
smart_wallet_count: 59
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0552 ENERGY

Coin: [[ENERGY-b20000f8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 328/220=1.49 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +98.23% (need +50..+300), 1h +545% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.13 (need >=0.82)
- [[Rule F3]] PASS: liq $60,157 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 328/220=1.49 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 68.12%, max drawdown 0.0%, 30m change 41.851%, first touch TP, hypothetical exit BREAKEVEN 0.306% → WIN
