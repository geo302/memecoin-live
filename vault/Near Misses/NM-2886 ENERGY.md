---
near_miss: "NM-2886"
symbol: "ENERGY"
contract: "0xC2E5DB31F9a09C8D401A9AA38929897a8707a872"
detected_at: "2026-12-20T17:52:43-05:00"
failed_check: "F1"
failed_detail: "5m +407% (need +50..+300), 1h +407% (need <= +3500)"
margin_diff: 107.0
margin_diff_pct: 35.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 414.105
max_drawdown_pct: -33.535
chg_30m_pct: 414.105
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -34.851
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-2886 ENERGY

Coin: [[ENERGY-c2e5a872]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +407% (need +50..+300), 1h +407% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +407% (need +50..+300), 1h +407% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $24,056 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 40/13=3.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 414.105%, max drawdown -33.535%, 30m change 414.105%, first touch SL, hypothetical exit STOP -34.851% → LOSS
