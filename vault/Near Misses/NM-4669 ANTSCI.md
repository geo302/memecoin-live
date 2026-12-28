---
near_miss: "NM-4669"
symbol: "ANTSCI"
contract: "0xB200000000000000000000f85068413DF03a1fB7"
detected_at: "2026-12-25T08:46:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 50/27=1.85 (need >=2)"
margin_diff: -0.148
margin_diff_pct: -7.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 118.99
max_drawdown_pct: -9.757
chg_30m_pct: 109.08
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.353
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4669 ANTSCI

Coin: [[ANTSCI-b2001fb7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 50/27=1.85 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.5% (need +50..+300), 1h +105% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $29,542 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 50/27=1.85 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 118.99%, max drawdown -9.757%, 30m change 109.08%, first touch TP, hypothetical exit TP 25.353% → WIN
