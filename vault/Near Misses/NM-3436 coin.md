---
near_miss: "NM-3436"
symbol: "솔라나"
contract: "0x71BD1BdF910d3a1f9A240469501F4893Daa0a59F"
detected_at: "2026-12-22T05:59:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/56=1.27 (need >=2)"
margin_diff: -0.732
margin_diff_pct: -36.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.971
max_drawdown_pct: -7.52
chg_30m_pct: -0.667
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.634
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3436 coin

Coin: [[coin-71bda59f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/56=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $38,326 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/56=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 2.971%, max drawdown -7.52%, 30m change -0.667%, first touch neither, hypothetical exit F6_TIME -2.634% → LOSS
