---
near_miss: "NM-1627"
symbol: "宮百萬"
contract: "0x65E397642FF00EF89d22fee16420af91E7A928F8"
detected_at: "2026-12-17T23:51:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/68=1.12 (need >=2)"
margin_diff: -0.882
margin_diff_pct: -44.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.449
max_drawdown_pct: 0.0
chg_30m_pct: 22.449
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.024
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1627 coin

Coin: [[coin-65e328f8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/68=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $36,089 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/68=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.449%, max drawdown 0.0%, 30m change 22.449%, first touch TP, hypothetical exit TP 20.024% → WIN
