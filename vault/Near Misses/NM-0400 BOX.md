---
near_miss: "NM-0400"
symbol: "BOX"
contract: "0xfC9c87FC14E5344AACac502169F1Ba7825408AfE"
detected_at: "2026-12-10T18:39:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/43=1.91 (need >=2)"
margin_diff: -0.093
margin_diff_pct: -4.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 236.153
max_drawdown_pct: -8.037
chg_30m_pct: 177.129
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 55.184
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0400 BOX

Coin: [[BOX-fc9c8afe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/43=1.91 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +245% (need +50..+300), 1h +344% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $25,691 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/43=1.91 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 236.153%, max drawdown -8.037%, 30m change 177.129%, first touch TP, hypothetical exit TP 55.184% → WIN
