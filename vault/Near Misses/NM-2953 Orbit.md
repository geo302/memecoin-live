---
near_miss: "NM-2953"
symbol: "Orbit"
contract: "0xBAb2C03053BE6d491542e40CB85f974Ff66b2263"
detected_at: "2026-12-20T22:00:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/68=1.15 (need >=2)"
margin_diff: -0.853
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.197
max_drawdown_pct: -6.781
chg_30m_pct: -1.652
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.6
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2953 Orbit

Coin: [[Orbit-bab22263]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/68=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,761 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/68=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 1.197%, max drawdown -6.781%, 30m change -1.652%, first touch neither, hypothetical exit F6_TIME -3.6% → LOSS
