---
near_miss: "NM-3452"
symbol: "BUNK"
contract: "0x50DEE50ad781850BfFCC4807acC0bD45C1bcaCa1"
detected_at: "2026-12-22T06:54:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/63=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.777
max_drawdown_pct: 0.0
chg_30m_pct: 6.777
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.663
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3452 BUNK

Coin: [[BUNK-50deaca1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/63=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $35,067 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/63=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 6.777%, max drawdown 0.0%, 30m change 6.777%, first touch neither, hypothetical exit F6_TIME 4.663% → WIN
