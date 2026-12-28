---
near_miss: "NM-5428"
symbol: "RUSHPAD"
contract: "0xB6f696FCc26635f9dDC7b9cc0C4Df493D4676609"
detected_at: "2026-12-27T18:13:13-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.198
margin_diff_pct: -24.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.837
max_drawdown_pct: 0.0
chg_30m_pct: 40.837
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.049
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5428 RUSHPAD

Coin: [[RUSHPAD-b6f66609]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $39,486 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 72/31=2.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 40.837%, max drawdown 0.0%, 30m change 40.837%, first touch TP, hypothetical exit TP 38.049% → WIN
