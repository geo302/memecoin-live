---
near_miss: "NM-5137"
symbol: "DREAM"
contract: "0xaf487f729ae0519097123b11e91eb9a37b95aa94"
detected_at: "2026-12-26T12:45:45-05:00"
failed_check: "F3"
failed_detail: "liq $16,027 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3973
margin_diff_pct: -19.86
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.256
max_drawdown_pct: 0.0
chg_30m_pct: 32.256
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.637
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5137 DREAM

Coin: [[DREAM-af48aa94]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,027 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +189.86% (need +50..+300), 1h +189.86% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,027 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 59/23=2.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.256%, max drawdown 0.0%, 30m change 32.256%, first touch TP, hypothetical exit TP 29.637% → WIN
