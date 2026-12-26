---
near_miss: "NM-3427"
symbol: "GOOSE"
contract: "0xb200000000000000000000cA6517108A17962BeE"
detected_at: "2026-12-22T05:37:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 31/23=1.35 (need >=2)"
margin_diff: -0.652
margin_diff_pct: -32.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 82.524
max_drawdown_pct: 0.0
chg_30m_pct: 82.524
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.208
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3427 GOOSE

Coin: [[GOOSE-b2002bee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 31/23=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.50 (need >=0.82)
- [[Rule F3]] PASS: liq $27,862 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 31/23=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 82.524%, max drawdown 0.0%, 30m change 82.524%, first touch TP, hypothetical exit TP 37.208% → WIN
