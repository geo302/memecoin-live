---
near_miss: "NM-5344"
symbol: "Hedwig"
contract: "0x7A38DD30f8E5cd6A7Ae950914E4AB9803C56306E"
detected_at: "2026-12-26T23:47:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 105/63=1.67 (need >=2)"
margin_diff: -0.333
margin_diff_pct: -16.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.018
max_drawdown_pct: 0.0
chg_30m_pct: 13.018
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.78
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5344 Hedwig

Coin: [[Hedwig-7a38306e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 105/63=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $37,992 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 105/63=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.018%, max drawdown 0.0%, 30m change 13.018%, first touch neither, hypothetical exit TIME_30M 10.78% → WIN
