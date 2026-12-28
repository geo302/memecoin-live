---
near_miss: "NM-5416"
symbol: "RUSHPAD"
contract: "0x58C0963BE582b619e623A52ddC040910A6E6ebAE"
detected_at: "2026-12-27T16:58:51-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.70 (need >=0.82)"
margin_diff: -0.117
margin_diff_pct: -14.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.8
max_drawdown_pct: 0.0
chg_30m_pct: 50.8
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.814
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5416 RUSHPAD

Coin: [[RUSHPAD-58c0ebae]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.70 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.70 (need >=0.82)
- [[Rule F3]] PASS: liq $37,031 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 80/37=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 50.8%, max drawdown 0.0%, 30m change 50.8%, first touch TP, hypothetical exit TP 47.814% → WIN
