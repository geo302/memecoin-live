---
near_miss: "NM-3613"
symbol: "RATTLE"
contract: "0xB13b2f4A8614719a6Be90393dD467C71B419e90e"
detected_at: "2026-12-22T17:30:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 600/359=1.67 (need >=2)"
margin_diff: -0.329
margin_diff_pct: -16.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 99.086
max_drawdown_pct: 0.0
chg_30m_pct: 28.166
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.222
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3613 RATTLE

Coin: [[RATTLE-b13be90e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 600/359=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.23% (need +50..+300), 1h +2741% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.69 (need >=0.82)
- [[Rule F3]] PASS: liq $74,827 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 600/359=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 99.086%, max drawdown 0.0%, 30m change 28.166%, first touch TP, hypothetical exit TP 22.222% → WIN
