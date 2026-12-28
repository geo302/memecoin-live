---
near_miss: "NM-0715"
symbol: "BUNKER"
contract: "0xC939D0853C64037D438145b89E2Ee9fcD4AD69eC"
detected_at: "2026-12-14T12:07:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 180/110=1.64 (need >=2)"
margin_diff: -0.364
margin_diff_pct: -18.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 71.095
max_drawdown_pct: -17.033
chg_30m_pct: 70.02
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.369
hypothetical_outcome: "WIN"
smart_wallet_count: 55
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0715 BUNKER

Coin: [[BUNKER-c93969ec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 180/110=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +53.81% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.66 (need >=0.82)
- [[Rule F3]] PASS: liq $33,038 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 180/110=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 71.095%, max drawdown -17.033%, 30m change 70.02%, first touch TP, hypothetical exit TP 21.369% → WIN
