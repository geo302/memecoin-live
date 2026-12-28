---
near_miss: "NM-3676"
symbol: "RATTLE"
contract: "0x970748a5e64E234276613C22603Aa9882D672944"
detected_at: "2026-12-22T21:37:03-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.77 (need >=0.82)"
margin_diff: -0.05
margin_diff_pct: -6.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 161.957
max_drawdown_pct: -0.194
chg_30m_pct: 161.957
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.624
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3676 RATTLE

Coin: [[RATTLE-97072944]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.77 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.77 (need >=0.82)
- [[Rule F3]] PASS: liq $20,344 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 40/18=2.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 161.957%, max drawdown -0.194%, 30m change 161.957%, first touch TP, hypothetical exit TP 27.624% → WIN
