---
near_miss: "NM-4889"
symbol: "RATTLE"
contract: "0xB2000000000000000000007662B20a34d4EfdB1f"
detected_at: "2026-12-25T22:30:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/63=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 230.149
max_drawdown_pct: 0.0
chg_30m_pct: 209.254
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 102.594
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4889 RATTLE

Coin: [[RATTLE-b200db1f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/63=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +84.87% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.62 (need >=0.82)
- [[Rule F3]] PASS: liq $30,178 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/63=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 230.149%, max drawdown 0.0%, 30m change 209.254%, first touch TP, hypothetical exit TP 102.594% → WIN
