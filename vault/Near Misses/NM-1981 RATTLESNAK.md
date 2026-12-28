---
near_miss: "NM-1981"
symbol: "RATTLESNAK"
contract: "0xfd97Eb4Aa8c90662F8F6D4A8548e4783C39fdA2b"
detected_at: "2026-12-18T20:50:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/73=1.08 (need >=2)"
margin_diff: -0.918
margin_diff_pct: -45.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.598
max_drawdown_pct: -0.95
chg_30m_pct: 7.598
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.467
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1981 RATTLESNAK

Coin: [[RATTLESNAK-fd97da2b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/73=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $41,020 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/73=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.598%, max drawdown -0.95%, 30m change 7.598%, first touch neither, hypothetical exit F6_TIME 5.467% → WIN
