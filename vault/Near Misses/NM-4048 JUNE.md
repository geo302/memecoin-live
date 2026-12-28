---
near_miss: "NM-4048"
symbol: "JUNE"
contract: "0x8228640D51393Dc0448B3CF81383f5190cb2Dcf6"
detected_at: "2026-12-23T21:20:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 100/78=1.28 (need >=2)"
margin_diff: -0.718
margin_diff_pct: -35.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.565
max_drawdown_pct: 0.0
chg_30m_pct: 11.565
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.355
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4048 JUNE

Coin: [[JUNE-8228dcf6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 100/78=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +282% (need +50..+300), 1h +282% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $45,102 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 100/78=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 11.565%, max drawdown 0.0%, 30m change 11.565%, first touch neither, hypothetical exit TIME_30M 9.355% → WIN
