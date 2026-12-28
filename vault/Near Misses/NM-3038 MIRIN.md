---
near_miss: "NM-3038"
symbol: "MIRIN"
contract: "0xb200000000000000000000f670f2c60D292b5966"
detected_at: "2026-12-21T05:25:03-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.41 (need >=0.82)"
margin_diff: -0.411
margin_diff_pct: -50.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 580.012
max_drawdown_pct: 0.0
chg_30m_pct: 560.149
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.241
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3038 MIRIN

Coin: [[MIRIN-b2005966]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.41 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.41 (need >=0.82)
- [[Rule F3]] PASS: liq $28,944 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 33/12=2.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 580.012%, max drawdown 0.0%, 30m change 560.149%, first touch TP, hypothetical exit TP 31.241% → WIN
