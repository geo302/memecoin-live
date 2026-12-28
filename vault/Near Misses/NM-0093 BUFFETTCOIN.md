---
near_miss: "NM-0093"
symbol: "BUFFETTCOIN"
contract: "0x0DA8FaA82192FfD51d9DeEB407A45713ba744937"
detected_at: "2026-12-01T18:46:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 175/93=1.88 (need >=2)"
margin_diff: -0.118
margin_diff_pct: -5.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.785
max_drawdown_pct: -18.694
chg_30m_pct: -18.253
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.431
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0093 BUFFETTCOIN

Coin: [[BUFFETTCOIN-0da84937]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 175/93=1.88 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $30,613 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 175/93=1.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.785%, max drawdown -18.694%, 30m change -18.253%, first touch SL, hypothetical exit BREAKEVEN -2.431% → LOSS
