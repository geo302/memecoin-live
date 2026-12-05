---
near_miss: "NM-0114"
symbol: "ANTS"
contract: "0xF707833C1E3b0C36f1f1C31D3BA6427892D453d2"
detected_at: "2026-12-03T12:28:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 275/155=1.77 (need >=2)"
margin_diff: -0.226
margin_diff_pct: -11.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.793
max_drawdown_pct: -41.226
chg_30m_pct: 20.368
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -38.744
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0114 ANTS

Coin: [[ANTS-f70753d2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 275/155=1.77 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +95.04% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 5.25 (need >=0.82)
- [[Rule F3]] PASS: liq $32,374 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 275/155=1.77 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 52.793%, max drawdown -41.226%, 30m change 20.368%, first touch SL, hypothetical exit STOP -38.744% → LOSS
