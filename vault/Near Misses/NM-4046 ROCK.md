---
near_miss: "NM-4046"
symbol: "ROCK"
contract: "0x77F44bA13B12114Dfa0659EF24f7c696575d9302"
detected_at: "2026-12-23T21:13:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/68=1.29 (need >=2)"
margin_diff: -0.706
margin_diff_pct: -35.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.446
max_drawdown_pct: 0.0
chg_30m_pct: 20.446
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.061
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4046 ROCK

Coin: [[ROCK-77f49302]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/68=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +273% (need +50..+300), 1h +273% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $44,583 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/68=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 20.446%, max drawdown 0.0%, 30m change 20.446%, first touch neither, hypothetical exit TIME_30M 18.061% → WIN
