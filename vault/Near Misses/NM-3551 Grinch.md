---
near_miss: "NM-3551"
symbol: "Grinch"
contract: "0x9e867065114E6202965f2e614163880885e79b4B"
detected_at: "2026-12-22T13:40:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/82=1.26 (need >=2)"
margin_diff: -0.744
margin_diff_pct: -37.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.882
max_drawdown_pct: 0.0
chg_30m_pct: 8.882
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.726
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3551 Grinch

Coin: [[Grinch-9e869b4b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/82=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.27 (need >=0.82)
- [[Rule F3]] PASS: liq $41,141 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/82=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 8.882%, max drawdown 0.0%, 30m change 8.882%, first touch neither, hypothetical exit F6_TIME 6.726% → WIN
