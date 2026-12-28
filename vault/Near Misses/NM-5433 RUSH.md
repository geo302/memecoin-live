---
near_miss: "NM-5433"
symbol: "RUSH"
contract: "0x44bB40dC41A7e7eb23Af33C880cCCd5F04b15eB9"
detected_at: "2026-12-27T19:10:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/62=1.40 (need >=2)"
margin_diff: -0.597
margin_diff_pct: -29.85
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 51.393
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.575
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-5433 RUSH

Coin: [[RUSH-44bb5eb9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/62=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $37,812 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/62=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status tracking, max gain 51.393%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 33.575% → tracking
