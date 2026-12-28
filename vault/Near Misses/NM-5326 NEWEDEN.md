---
near_miss: "NM-5326"
symbol: "NEWEDEN"
contract: "0xB200000000000000000000d248503f35dba1Ef22"
detected_at: "2026-12-26T22:57:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 214/117=1.83 (need >=2)"
margin_diff: -0.171
margin_diff_pct: -8.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.933
max_drawdown_pct: -20.385
chg_30m_pct: -2.001
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.995
hypothetical_outcome: "WIN"
smart_wallet_count: 77
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5326 NEWEDEN

Coin: [[NEWEDEN-b200ef22]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 214/117=1.83 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +60.6% (need +50..+300), 1h +755% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.66 (need >=0.82)
- [[Rule F3]] PASS: liq $76,533 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 214/117=1.83 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 9.933%, max drawdown -20.385%, 30m change -2.001%, first touch SL, hypothetical exit F6_TIME 4.995% → WIN
