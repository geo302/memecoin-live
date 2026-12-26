---
near_miss: "NM-0780"
symbol: "ORIGAMI"
contract: "0x715FA61A1c7d02d55f082e8A5190952bF4b596F2"
detected_at: "2026-12-15T09:54:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/76=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.349
max_drawdown_pct: 0.0
chg_30m_pct: 15.349
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.065
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0780 ORIGAMI

Coin: [[ORIGAMI-715f96f2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/76=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $32,922 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/76=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.349%, max drawdown 0.0%, 30m change 15.349%, first touch neither, hypothetical exit TIME_30M 13.065% → WIN
