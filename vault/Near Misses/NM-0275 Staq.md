---
near_miss: "NM-0275"
symbol: "Staq"
contract: "0xb6344ce8d5d38805e682df405d598fc0a694f777"
detected_at: "2026-12-08T09:14:37-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.197
margin_diff_pct: -24.02
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.941
max_drawdown_pct: 0.0
chg_30m_pct: 0.941
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.057
hypothetical_outcome: "LOSS"
smart_wallet_count: 44
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0275 Staq

Coin: [[Staq-b634f777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +124.04% (need +50..+300), 1h +286.87% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $22,257 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 99/47=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.941%, max drawdown 0.0%, 30m change 0.941%, first touch neither, hypothetical exit F6_TIME -1.057% → LOSS
