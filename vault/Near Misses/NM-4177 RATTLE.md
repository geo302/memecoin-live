---
near_miss: "NM-4177"
symbol: "RATTLE"
contract: "0xb2000000000000000000003b7d7b58928a0db2Ae"
detected_at: "2026-12-24T04:07:23-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.56 (need >=0.82)"
margin_diff: -0.263
margin_diff_pct: -32.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 170.844
max_drawdown_pct: 0.0
chg_30m_pct: 92.776
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.994
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4177 RATTLE

Coin: [[RATTLE-b200b2ae]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.56 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.56 (need >=0.82)
- [[Rule F3]] PASS: liq $33,542 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 33/8=4.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 170.844%, max drawdown 0.0%, 30m change 92.776%, first touch TP, hypothetical exit TP 42.994% → WIN
