---
near_miss: "NM-4242"
symbol: "BARK"
contract: "0xb039FCf6974B332C2a41f16142C2E2E217fd6Fa8"
detected_at: "2026-12-24T07:41:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/69=1.26 (need >=2)"
margin_diff: -0.739
margin_diff_pct: -36.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.856
max_drawdown_pct: -1.983
chg_30m_pct: 16.856
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.542
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4242 BARK

Coin: [[BARK-b0396fa8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/69=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +260% (need +50..+300), 1h +260% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $44,679 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/69=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 16.856%, max drawdown -1.983%, 30m change 16.856%, first touch neither, hypothetical exit TIME_30M 14.542% → WIN
