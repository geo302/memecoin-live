---
near_miss: "NM-3056"
symbol: "Blub"
contract: "0xB200000000000000000000f664593651F4CBD7A2"
detected_at: "2026-12-21T06:33:05-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.74 (need >=0.82)"
margin_diff: -0.08
margin_diff_pct: -9.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.602
max_drawdown_pct: -29.463
chg_30m_pct: 6.856
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -9.018
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3056 Blub

Coin: [[Blub-b200d7a2]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.74 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.74 (need >=0.82)
- [[Rule F3]] PASS: liq $28,041 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/27=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 20.602%, max drawdown -29.463%, 30m change 6.856%, first touch SL, hypothetical exit BREAKEVEN -9.018% → LOSS
