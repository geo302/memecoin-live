---
near_miss: "NM-5063"
symbol: "DEX"
contract: "0xD827f8ACfDEAa67e6f05834Cb7941497A35e8106"
detected_at: "2026-12-26T08:10:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/48=1.44 (need >=2)"
margin_diff: -0.562
margin_diff_pct: -28.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.748
max_drawdown_pct: 0.0
chg_30m_pct: 15.301
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.199
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5063 DEX

Coin: [[DEX-d8278106]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/48=1.44 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $42,935 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/48=1.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 28.748%, max drawdown 0.0%, 30m change 15.301%, first touch TP, hypothetical exit TP 26.199% → WIN
