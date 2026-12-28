---
near_miss: "NM-2892"
symbol: "Surplus"
contract: "0x29d5397dE43C0A76c1B724186716cfc7d13868Ae"
detected_at: "2026-12-20T18:10:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.77 (need >=0.82)"
margin_diff: -0.05
margin_diff_pct: -6.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 207.395
max_drawdown_pct: -3.119
chg_30m_pct: 161.212
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 56.36
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2892 Surplus

Coin: [[Surplus-29d568ae]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.77 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +266% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.77 (need >=0.82)
- [[Rule F3]] PASS: liq $26,002 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 33/15=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 207.395%, max drawdown -3.119%, 30m change 161.212%, first touch TP, hypothetical exit TP 56.36% → WIN
