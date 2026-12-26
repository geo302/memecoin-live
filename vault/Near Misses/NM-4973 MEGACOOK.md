---
near_miss: "NM-4973"
symbol: "MEGACOOK"
contract: "0x1dFE0dCBB7A0BcB84873e5c7712aa05143152DBA"
detected_at: "2026-12-26T02:36:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/55=1.44 (need >=2)"
margin_diff: -0.564
margin_diff_pct: -28.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.671
max_drawdown_pct: -7.146
chg_30m_pct: 25.671
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.183
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4973 MEGACOOK

Coin: [[MEGACOOK-1dfe2dba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/55=1.44 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +275% (need +50..+300), 1h +275% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $45,407 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/55=1.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 25.671%, max drawdown -7.146%, 30m change 25.671%, first touch TP, hypothetical exit TP 23.183% → WIN
