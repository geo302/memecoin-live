---
near_miss: "NM-5135"
symbol: "GOTC"
contract: "0xC4AEc46f94E411dFc13030a8b6c1a55B59943F43"
detected_at: "2026-12-26T12:39:15-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.203
margin_diff_pct: -24.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.815
max_drawdown_pct: 0.0
chg_30m_pct: 48.815
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.475
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5135 GOTC

Coin: [[GOTC-c4ae3f43]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $37,467 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/32=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 48.815%, max drawdown 0.0%, 30m change 48.815%, first touch TP, hypothetical exit TP 44.475% → WIN
