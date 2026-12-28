---
near_miss: "NM-2823"
symbol: "ERA"
contract: "0xb2000000000000000000001993ad8d5a79c04201"
detected_at: "2026-12-20T14:45:51-05:00"
failed_check: "F3"
failed_detail: "liq $15,973 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4027
margin_diff_pct: -20.14
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.156
max_drawdown_pct: -83.367
chg_30m_pct: -83.367
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.247
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-2823 ERA

Coin: [[ERA-b2004201]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,973 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +275% (need +50..+300), 1h +329% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,973 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 109/40=2.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 51.156%, max drawdown -83.367%, 30m change -83.367%, first touch TP, hypothetical exit BREAKEVEN 0.247% → WIN
