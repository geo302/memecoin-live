---
near_miss: "NM-5091"
symbol: "SolZ"
contract: "0x030415Bad97342B11a9f97B73747e7EE497e56B8"
detected_at: "2026-12-26T10:04:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 113/86=1.31 (need >=2)"
margin_diff: -0.686
margin_diff_pct: -34.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.662
max_drawdown_pct: 0.0
chg_30m_pct: 9.662
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.491
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5091 SolZ

Coin: [[SolZ-030456b8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 113/86=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +300% (need +50..+300), 1h +300% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.33 (need >=0.82)
- [[Rule F3]] PASS: liq $47,381 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 113/86=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 9.662%, max drawdown 0.0%, 30m change 9.662%, first touch neither, hypothetical exit F6_TIME 7.491% → WIN
