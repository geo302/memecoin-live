---
near_miss: "NM-5358"
symbol: "BabyGrok"
contract: "0xBB775Ce60E763369B7622890cA96295d1aC6e4B6"
detected_at: "2026-12-27T00:30:12-05:00"
failed_check: "F3"
failed_detail: "liq $16,491 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3509
margin_diff_pct: -17.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 135.527
max_drawdown_pct: 0.0
chg_30m_pct: 135.527
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.589
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5358 BabyGrok

Coin: [[BabyGrok-bb77e4b6]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,491 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,491 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 64/26=2.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 135.527%, max drawdown 0.0%, 30m change 135.527%, first touch TP, hypothetical exit TP 39.589% → WIN
