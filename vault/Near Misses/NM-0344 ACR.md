---
near_miss: "NM-0344"
symbol: "ACR"
contract: "0x97a7273f62FEe52ebEbC2651cDF4B4568dAD6e09"
detected_at: "2026-12-09T14:12:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 376/237=1.59 (need >=2)"
margin_diff: -0.414
margin_diff_pct: -20.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.59
max_drawdown_pct: -34.241
chg_30m_pct: -2.541
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -27.893
hypothetical_outcome: "LOSS"
smart_wallet_count: 74
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0344 ACR

Coin: [[ACR-97a76e09]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 376/237=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.84% (need +50..+300), 1h +2093% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.42 (need >=0.82)
- [[Rule F3]] PASS: liq $62,612 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 376/237=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 8.59%, max drawdown -34.241%, 30m change -2.541%, first touch SL, hypothetical exit STOP -27.893% → LOSS
