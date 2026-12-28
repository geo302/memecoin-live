---
near_miss: "NM-1050"
symbol: "BROK"
contract: "0x725Ce7307fAabFED78720CE41Ff67ad736be4Dc0"
detected_at: "2026-12-16T07:45:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/61=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.658
max_drawdown_pct: 0.0
chg_30m_pct: 35.658
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.972
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1050 BROK

Coin: [[BROK-725c4dc0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/61=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $33,913 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/61=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.658%, max drawdown 0.0%, 30m change 35.658%, first touch TP, hypothetical exit TP 32.972% → WIN
