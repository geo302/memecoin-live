---
near_miss: "NM-4468"
symbol: "COINCHAIN"
contract: "0x8d98f1146D0e6d85C965cA3BA41946cd1CA587E8"
detected_at: "2026-12-24T20:43:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/51=1.24 (need >=2)"
margin_diff: -0.765
margin_diff_pct: -38.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.432
max_drawdown_pct: 0.0
chg_30m_pct: 48.432
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.959
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4468 COINCHAIN

Coin: [[COINCHAIN-8d9887e8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/51=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,247 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/51=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 48.432%, max drawdown 0.0%, 30m change 48.432%, first touch TP, hypothetical exit TP 20.959% → WIN
