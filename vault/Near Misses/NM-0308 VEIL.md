---
near_miss: "NM-0308"
symbol: "VEIL"
contract: "0x8274071d5E6157A17beF78cDfd8E4d2954a0e053"
detected_at: "2026-12-09T02:54:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/42=1.95 (need >=2)"
margin_diff: -0.048
margin_diff_pct: -2.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.021
max_drawdown_pct: -24.164
chg_30m_pct: 2.338
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.273
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0308 VEIL

Coin: [[VEIL-8274e053]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/42=1.95 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +267% (need +50..+300), 1h +748% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $27,753 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/42=1.95 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 48.021%, max drawdown -24.164%, 30m change 2.338%, first touch TP, hypothetical exit TP 19.273% → WIN
