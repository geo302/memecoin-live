---
near_miss: "NM-1591"
symbol: "Ollie"
contract: "0x14d86B18015513b6205578cf9B8A4489C816dB5B"
detected_at: "2026-12-17T20:46:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/57=1.63 (need >=2)"
margin_diff: -0.368
margin_diff_pct: -18.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.194
max_drawdown_pct: -0.735
chg_30m_pct: 1.194
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.81
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1591 Ollie

Coin: [[Ollie-14d8db5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/57=1.63 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +103% (need +50..+300), 1h +609% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.71 (need >=0.82)
- [[Rule F3]] PASS: liq $25,185 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/57=1.63 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 1.194%, max drawdown -0.735%, 30m change 1.194%, first touch neither, hypothetical exit F6_TIME -0.81% → LOSS
