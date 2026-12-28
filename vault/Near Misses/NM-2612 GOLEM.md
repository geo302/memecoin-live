---
near_miss: "NM-2612"
symbol: "GOLEM"
contract: "0xB20000000000000000000037C18D03002E66B43A"
detected_at: "2026-12-20T04:05:15-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.56 (need >=0.82)"
margin_diff: -0.256
margin_diff_pct: -31.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.259
max_drawdown_pct: -9.63
chg_30m_pct: 9.884
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.799
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2612 GOLEM

Coin: [[GOLEM-b200b43a]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.56 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +59.59% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.56 (need >=0.82)
- [[Rule F3]] PASS: liq $36,281 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 86/40=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 24.259%, max drawdown -9.63%, 30m change 9.884%, first touch TP, hypothetical exit TP 21.799% → WIN
