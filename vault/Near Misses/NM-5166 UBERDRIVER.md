---
near_miss: "NM-5166"
symbol: "UBERDRIVER"
contract: "0x2aC4E09468c8DA6483bc2F3126A5edD22a00AB4d"
detected_at: "2026-12-26T14:12:39-05:00"
failed_check: "F3"
failed_detail: "liq $19,719 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -281
margin_diff_pct: -1.41
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.713
max_drawdown_pct: 0.0
chg_30m_pct: 42.713
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.848
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5166 UBERDRIVER

Coin: [[UBERDRIVER-2ac4ab4d]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,719 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +270% (need +50..+300), 1h +270% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.16 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,719 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 75/31=2.42 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 42.713%, max drawdown 0.0%, 30m change 42.713%, first touch TP, hypothetical exit TP 27.848% → WIN
