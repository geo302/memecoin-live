---
near_miss: "NM-5191"
symbol: "neuron"
contract: "0xE60A00bdb6EDa0A63aA7b05eac125A95F92926FE"
detected_at: "2026-12-26T15:07:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 108/65=1.66 (need >=2)"
margin_diff: -0.338
margin_diff_pct: -16.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.742
max_drawdown_pct: 0.0
chg_30m_pct: 3.742
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.687
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5191 neuron

Coin: [[neuron-e60a26fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 108/65=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,669 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 108/65=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.742%, max drawdown 0.0%, 30m change 3.742%, first touch neither, hypothetical exit F6_TIME 1.687% → WIN
