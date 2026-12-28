---
near_miss: "NM-2340"
symbol: "SixM"
contract: "0xA90270a36dc2b86F507CEEe6fd67BaA6302E7b84"
detected_at: "2026-12-19T14:04:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/68=1.15 (need >=2)"
margin_diff: -0.853
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.029
max_drawdown_pct: 0.0
chg_30m_pct: 16.704
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.613
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2340 SixM

Coin: [[SixM-a9027b84]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/68=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $40,762 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/68=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.029%, max drawdown 0.0%, 30m change 16.704%, first touch TP, hypothetical exit TP 19.613% → WIN
