---
near_miss: "NM-1735"
symbol: "CLANK"
contract: "0xb2000000000000000000000B0eD1fdbdB66A3E01"
detected_at: "2026-12-18T07:58:56-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.50 (need >=0.82)"
margin_diff: -0.321
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 92.812
max_drawdown_pct: -25.52
chg_30m_pct: 79.994
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.742
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-1735 CLANK

Coin: [[CLANK-b2003e01]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.50 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.50 (need >=0.82)
- [[Rule F3]] PASS: liq $30,235 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 26/7=3.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 92.812%, max drawdown -25.52%, 30m change 79.994%, first touch SL, hypothetical exit STOP -14.742% → LOSS
