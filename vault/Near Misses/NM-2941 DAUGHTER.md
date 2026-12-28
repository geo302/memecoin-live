---
near_miss: "NM-2941"
symbol: "DAUGHTER"
contract: "0x033aC472a726e4C2eA78f2E941354FD8bcaab728"
detected_at: "2026-12-20T21:14:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/49=1.35 (need >=2)"
margin_diff: -0.653
margin_diff_pct: -32.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.319
max_drawdown_pct: 0.0
chg_30m_pct: 40.319
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.968
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2941 DAUGHTER

Coin: [[DAUGHTER-033ab728]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/49=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $34,675 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/49=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 40.319%, max drawdown 0.0%, 30m change 40.319%, first touch TP, hypothetical exit TP 33.968% → WIN
