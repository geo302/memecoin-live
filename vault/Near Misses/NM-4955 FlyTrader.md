---
near_miss: "NM-4955"
symbol: "FlyTrader"
contract: "0xe98Eb3Bf72f562f0eCC1c6509260AfF6D1d24Ce1"
detected_at: "2026-12-26T01:37:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/52=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.083
max_drawdown_pct: 0.0
chg_30m_pct: 2.083
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.062
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4955 FlyTrader

Coin: [[FlyTrader-e98e4ce1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/52=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $41,341 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/52=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 5.2%, hp n/r]

## 30-minute tracking
status done, max gain 2.083%, max drawdown 0.0%, 30m change 2.083%, first touch neither, hypothetical exit F6_TIME 0.062% → WIN
