---
near_miss: "NM-1334"
symbol: "🌸"
contract: "0xB876Fe6e3Aea864B7F2c5fDF5760D331a067a76e"
detected_at: "2026-12-17T05:32:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/65=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.536
max_drawdown_pct: 0.0
chg_30m_pct: 45.536
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.309
hypothetical_outcome: "WIN"
smart_wallet_count: 10
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1334 coin

Coin: [[coin-b876a76e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/65=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $32,485 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/65=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 45.536%, max drawdown 0.0%, 30m change 45.536%, first touch TP, hypothetical exit TP 25.309% → WIN
