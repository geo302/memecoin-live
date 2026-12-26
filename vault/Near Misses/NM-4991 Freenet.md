---
near_miss: "NM-4991"
symbol: "Freenet"
contract: "0xabaD8435Ccaf86579126b272BC0c3952EB2E50D4"
detected_at: "2026-12-26T03:53:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/57=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.401
max_drawdown_pct: 0.0
chg_30m_pct: 42.401
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.749
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4991 Freenet

Coin: [[Freenet-abad50d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/57=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $41,386 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/57=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 42.401%, max drawdown 0.0%, 30m change 42.401%, first touch TP, hypothetical exit TP 35.749% → WIN
