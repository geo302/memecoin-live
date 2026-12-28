---
near_miss: "NM-5306"
symbol: "organoid"
contract: "0x6a9D25204a88299E696940E8F4021F21D26d3520"
detected_at: "2026-12-26T21:25:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 112/81=1.38 (need >=2)"
margin_diff: -0.617
margin_diff_pct: -30.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.606
max_drawdown_pct: 0.0
chg_30m_pct: 29.606
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.04
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5306 organoid

Coin: [[organoid-6a9d3520]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 112/81=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $34,714 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 112/81=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.606%, max drawdown 0.0%, 30m change 29.606%, first touch TP, hypothetical exit TP 27.04% → WIN
