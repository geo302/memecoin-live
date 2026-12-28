---
near_miss: "NM-5265"
symbol: "Cryptokoin"
contract: "0xd966FE562B155f62681E40d16bFd8266D8E3C3e8"
detected_at: "2026-12-26T19:11:56-05:00"
failed_check: "F3"
failed_detail: "liq $16,523 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3477
margin_diff_pct: -17.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.47
max_drawdown_pct: 0.0
chg_30m_pct: 9.47
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.303
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5265 Cryptokoin

Coin: [[Cryptokoin-d966c3e8]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,523 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,523 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 48/18=2.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 30.9%, hp n/r]

## 30-minute tracking
status done, max gain 9.47%, max drawdown 0.0%, 30m change 9.47%, first touch neither, hypothetical exit F6_TIME 7.303% → WIN
