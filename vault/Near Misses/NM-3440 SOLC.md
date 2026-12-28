---
near_miss: "NM-3440"
symbol: "SOLC"
contract: "0x9bA755f703aAd66EE0D21946c7E31fD475B224f5"
detected_at: "2026-12-22T06:13:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/63=1.30 (need >=2)"
margin_diff: -0.698
margin_diff_pct: -34.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.418
max_drawdown_pct: 0.0
chg_30m_pct: 7.418
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.291
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3440 SOLC

Coin: [[SOLC-9ba724f5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/63=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,609 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/63=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.418%, max drawdown 0.0%, 30m change 7.418%, first touch neither, hypothetical exit F6_TIME 5.291% → WIN
