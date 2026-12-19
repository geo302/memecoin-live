---
near_miss: "NM-1646"
symbol: "ABR"
contract: "0x441D5Ca5E47d38a6DA48b67e34D2FEcdAA612077"
detected_at: "2026-12-18T01:25:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 396/284=1.39 (need >=2)"
margin_diff: -0.606
margin_diff_pct: -30.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.937
max_drawdown_pct: -36.846
chg_30m_pct: 35.937
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.219
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1646 ABR

Coin: [[ABR-441d2077]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 396/284=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +59.6% (need +50..+300), 1h +313% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.74 (need >=0.82)
- [[Rule F3]] PASS: liq $77,858 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 396/284=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 35.937%, max drawdown -36.846%, 30m change 35.937%, first touch SL, hypothetical exit STOP -19.219% → LOSS
