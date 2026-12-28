---
near_miss: "NM-0365"
symbol: "dcock"
contract: "0x47008fEa69D8CC4aFE186Ad5fd20022b0136D799"
detected_at: "2026-12-10T03:13:44-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.194
margin_diff_pct: -23.66
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.943
max_drawdown_pct: 0.0
chg_30m_pct: 10.943
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.746
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0365 dcock

Coin: [[dcock-4700d799]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+300), 1h +257% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $22,431 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/41=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.943%, max drawdown 0.0%, 30m change 10.943%, first touch neither, hypothetical exit F6_TIME 8.746% → WIN
