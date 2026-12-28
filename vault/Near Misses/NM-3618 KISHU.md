---
near_miss: "NM-3618"
symbol: "KISHU"
contract: "0x91274145375dca3e3160E833C0B3d1d5f41668Bf"
detected_at: "2026-12-22T17:49:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/68=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.939
max_drawdown_pct: 0.0
chg_30m_pct: 49.939
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 46.97
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3618 KISHU

Coin: [[KISHU-912768bf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/68=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $39,144 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/68=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 49.939%, max drawdown 0.0%, 30m change 49.939%, first touch TP, hypothetical exit TP 46.97% → WIN
