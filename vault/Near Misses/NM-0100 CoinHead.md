---
near_miss: "NM-0100"
symbol: "CoinHead"
contract: "0xb200000000000000000000653c562b8EE60f9D01"
detected_at: "2026-12-02T10:36:56-05:00"
failed_check: "F3"
failed_detail: "liq $16,329 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -13671
margin_diff_pct: -45.57
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.253
max_drawdown_pct: -23.065
chg_30m_pct: 48.503
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.646
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0100 CoinHead

Coin: [[CoinHead-b2009d01]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,329 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +55.71% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.36 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,329 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 398/62=6.42 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 50.253%, max drawdown -23.065%, 30m change 48.503%, first touch SL, hypothetical exit STOP -13.646% → LOSS
