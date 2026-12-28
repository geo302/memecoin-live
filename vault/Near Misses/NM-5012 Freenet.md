---
near_miss: "NM-5012"
symbol: "Freenet"
contract: "0xC38057adabe5466b9dD78176e1F00b5731905B2B"
detected_at: "2026-12-26T05:07:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/59=1.37 (need >=2)"
margin_diff: -0.627
margin_diff_pct: -31.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.276
max_drawdown_pct: 0.0
chg_30m_pct: 26.276
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.776
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5012 Freenet

Coin: [[Freenet-c3805b2b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/59=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $40,204 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/59=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 26.276%, max drawdown 0.0%, 30m change 26.276%, first touch TP, hypothetical exit TP 23.776% → WIN
