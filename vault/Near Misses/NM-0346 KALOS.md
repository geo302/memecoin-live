---
near_miss: "NM-0346"
symbol: "KALOS"
contract: "0xE792555c82f3992D33311C6F81aC27d6F0B44384"
detected_at: "2026-12-09T14:55:51-05:00"
failed_check: "F1"
failed_detail: "5m +30.29% (need +50..+300), 1h +501% (need <= +3500)"
margin_diff: -19.71
margin_diff_pct: -39.42
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.915
max_drawdown_pct: -14.322
chg_30m_pct: -7.246
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.038
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0346 KALOS

Coin: [[KALOS-e7924384]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +30.29% (need +50..+300), 1h +501% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +30.29% (need +50..+300), 1h +501% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.83 (need >=0.82)
- [[Rule F3]] PASS: liq $30,637 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 375/125=3.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 4.915%, max drawdown -14.322%, 30m change -7.246%, first touch SL, hypothetical exit F6_TIME -10.038% → LOSS
