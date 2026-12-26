---
near_miss: "NM-3854"
symbol: "Commons"
contract: "0xc46e1822DAB3132a5874A0b8F2140Af9e2093442"
detected_at: "2026-12-23T08:45:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/52=1.10 (need >=2)"
margin_diff: -0.904
margin_diff_pct: -45.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.484
max_drawdown_pct: 0.0
chg_30m_pct: 29.484
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.919
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3854 Commons

Coin: [[Commons-c46e3442]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/52=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $35,558 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/52=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.484%, max drawdown 0.0%, 30m change 29.484%, first touch TP, hypothetical exit TP 26.919% → WIN
