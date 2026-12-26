---
near_miss: "NM-0700"
symbol: "ENERGY"
contract: "0xdb48e72A9816337E9DF3D7E773C93722E1f60728"
detected_at: "2026-12-14T04:01:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 188/157=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.635
max_drawdown_pct: -32.679
chg_30m_pct: -31.72
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.994
hypothetical_outcome: "LOSS"
smart_wallet_count: 76
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0700 ENERGY

Coin: [[ENERGY-db480728]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 188/157=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.04 (need >=0.82)
- [[Rule F3]] PASS: liq $55,912 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 188/157=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 16.635%, max drawdown -32.679%, 30m change -31.72%, first touch SL, hypothetical exit BREAKEVEN -2.994% → LOSS
