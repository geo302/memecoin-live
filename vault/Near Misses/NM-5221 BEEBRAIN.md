---
near_miss: "NM-5221"
symbol: "BEEBRAIN"
contract: "0x167B136c037806d6472ee8BaC350a343b3fA041e"
detected_at: "2026-12-26T16:19:14-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.71 (need >=0.82)"
margin_diff: -0.115
margin_diff_pct: -14.02
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.349
max_drawdown_pct: 0.0
chg_30m_pct: 17.36
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.575
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5221 BEEBRAIN

Coin: [[BEEBRAIN-167b041e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.71 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.71 (need >=0.82)
- [[Rule F3]] PASS: liq $36,349 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/39=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 31.349%, max drawdown 0.0%, 30m change 17.36%, first touch TP, hypothetical exit TP 21.575% → WIN
