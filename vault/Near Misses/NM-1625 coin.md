---
near_miss: "NM-1625"
symbol: "宮百萬"
contract: "0xe8DfdE1be99CfA802e71EcFB0C3b169864bF0801"
detected_at: "2026-12-17T23:40:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/75=1.05 (need >=2)"
margin_diff: -0.947
margin_diff_pct: -47.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.303
max_drawdown_pct: -1.913
chg_30m_pct: 4.303
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.238
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1625 coin

Coin: [[coin-e8df0801]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/75=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $35,478 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/75=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 4.303%, max drawdown -1.913%, 30m change 4.303%, first touch neither, hypothetical exit F6_TIME 2.238% → WIN
