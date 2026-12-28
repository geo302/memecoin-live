---
near_miss: "NM-0714"
symbol: "BUNKER"
contract: "0xC939D0853C64037D438145b89E2Ee9fcD4AD69eC"
detected_at: "2026-12-14T11:05:18-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.81 (need >=0.82)"
margin_diff: -0.009
margin_diff_pct: -1.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 363.992
max_drawdown_pct: -0.821
chg_30m_pct: 363.992
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.404
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0714 BUNKER

Coin: [[BUNKER-c93969ec]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.81 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +87.79% (need +50..+300), 1h +443% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.81 (need >=0.82)
- [[Rule F3]] PASS: liq $21,417 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 46/22=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 363.992%, max drawdown -0.821%, 30m change 363.992%, first touch TP, hypothetical exit BREAKEVEN 0.404% → WIN
