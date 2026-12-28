---
near_miss: "NM-4703"
symbol: "ARRAKEEN"
contract: "0x63979C014a0B7D6e3F158762263d22c1351f46bE"
detected_at: "2026-12-25T11:04:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/44=1.39 (need >=2)"
margin_diff: -0.614
margin_diff_pct: -30.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 61.327
max_drawdown_pct: 0.0
chg_30m_pct: 61.327
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.979
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4703 ARRAKEEN

Coin: [[ARRAKEEN-639746be]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/44=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,570 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/44=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 61.327%, max drawdown 0.0%, 30m change 61.327%, first touch TP, hypothetical exit TP 45.979% → WIN
