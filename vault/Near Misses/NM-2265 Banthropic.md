---
near_miss: "NM-2265"
symbol: "Banthropic"
contract: "0x1f3cf10D2ce39B48a7E7b7F6F990919Ca3d7C44a"
detected_at: "2026-12-19T10:03:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 123/80=1.54 (need >=2)"
margin_diff: -0.462
margin_diff_pct: -23.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.016
max_drawdown_pct: 0.0
chg_30m_pct: 32.016
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.402
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2265 Banthropic

Coin: [[Banthropic-1f3cc44a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 123/80=1.54 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +668% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.91 (need >=0.82)
- [[Rule F3]] PASS: liq $28,321 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 123/80=1.54 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.016%, max drawdown 0.0%, 30m change 32.016%, first touch TP, hypothetical exit TP 29.402% → WIN
