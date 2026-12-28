---
near_miss: "NM-1061"
symbol: "AgenC"
contract: "0x96CD78867E39160451bdDffA7Fd41D93bcBf2736"
detected_at: "2026-12-16T08:55:39-05:00"
failed_check: "F3"
failed_detail: "liq $15,336 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4664
margin_diff_pct: -23.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.801
max_drawdown_pct: 0.0
chg_30m_pct: 21.801
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.389
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-1061 AgenC

Coin: [[AgenC-96cd2736]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,336 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,336 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 34/13=2.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 21.801%, max drawdown 0.0%, 30m change 21.801%, first touch TP, hypothetical exit TP 19.389% → WIN
