---
near_miss: "NM-4548"
symbol: "bOHM"
contract: "0xb200000000000000000000fC6B5b2EA8e4caE601"
detected_at: "2026-12-25T01:17:24-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.81 (need >=0.82)"
margin_diff: -0.011
margin_diff_pct: -1.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.152
max_drawdown_pct: -1.063
chg_30m_pct: 25.152
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.674
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4548 bOHM

Coin: [[bOHM-b200e601]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.81 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +51.35% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.81 (need >=0.82)
- [[Rule F3]] PASS: liq $41,968 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/45=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 25.152%, max drawdown -1.063%, 30m change 25.152%, first touch TP, hypothetical exit TP 22.674% → WIN
