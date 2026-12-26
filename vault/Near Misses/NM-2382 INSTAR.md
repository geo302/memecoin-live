---
near_miss: "NM-2382"
symbol: "INSTAR"
contract: "0xbF336d1E0b40bc30793F8453e2dCdB7C00474Cb3"
detected_at: "2026-12-19T16:14:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/81=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.815
max_drawdown_pct: 0.0
chg_30m_pct: 31.815
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.205
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2382 INSTAR

Coin: [[INSTAR-bf334cb3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/81=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $35,700 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/81=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 31.815%, max drawdown 0.0%, 30m change 31.815%, first touch TP, hypothetical exit TP 29.205% → WIN
