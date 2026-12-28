---
near_miss: "NM-3483"
symbol: "BARO"
contract: "0xAEa384F5da2b5A678B3EB4DCB89e3a5cC4099028"
detected_at: "2026-12-22T08:40:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.50 (need >=0.82)"
margin_diff: -0.317
margin_diff_pct: -38.66
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 102.754
max_drawdown_pct: 0.0
chg_30m_pct: 87.255
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.149
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3483 BARO

Coin: [[BARO-aea39028]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.50 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +64.28% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.50 (need >=0.82)
- [[Rule F3]] PASS: liq $35,493 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 88/34=2.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 102.754%, max drawdown 0.0%, 30m change 87.255%, first touch TP, hypothetical exit TP 41.149% → WIN
