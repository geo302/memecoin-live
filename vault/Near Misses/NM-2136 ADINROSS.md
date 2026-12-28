---
near_miss: "NM-2136"
symbol: "ADINROSS"
contract: "0xA3C95405fBa9594293DB2836eCD583ba0bc2F2f2"
detected_at: "2026-12-19T04:21:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/76=1.05 (need >=2)"
margin_diff: -0.947
margin_diff_pct: -47.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.824
max_drawdown_pct: 0.0
chg_30m_pct: 38.824
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.075
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2136 ADINROSS

Coin: [[ADINROSS-a3c9f2f2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/76=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $39,219 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/76=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 38.824%, max drawdown 0.0%, 30m change 38.824%, first touch TP, hypothetical exit TP 36.075% → WIN
