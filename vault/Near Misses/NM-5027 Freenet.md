---
near_miss: "NM-5027"
symbol: "Freenet"
contract: "0xad096B10E43F0F5D3dC224B6aFD3a0950aB0eA7a"
detected_at: "2026-12-26T05:53:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/58=1.41 (need >=2)"
margin_diff: -0.586
margin_diff_pct: -29.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.083
max_drawdown_pct: 0.0
chg_30m_pct: 33.083
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.447
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5027 Freenet

Coin: [[Freenet-ad09ea7a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/58=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $44,864 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/58=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 33.083%, max drawdown 0.0%, 30m change 33.083%, first touch TP, hypothetical exit TP 30.447% → WIN
