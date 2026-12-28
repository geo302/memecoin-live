---
near_miss: "NM-4657"
symbol: "Eva"
contract: "0x1A35dA8b6e821141dc978779b75202FcDde125eb"
detected_at: "2026-12-25T08:05:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/73=1.25 (need >=2)"
margin_diff: -0.753
margin_diff_pct: -37.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.587
max_drawdown_pct: -3.032
chg_30m_pct: 14.587
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.318
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4657 Eva

Coin: [[Eva-1a3525eb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/73=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +280% (need +50..+300), 1h +280% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $46,815 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/73=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 14.587%, max drawdown -3.032%, 30m change 14.587%, first touch neither, hypothetical exit TIME_30M 12.318% → WIN
