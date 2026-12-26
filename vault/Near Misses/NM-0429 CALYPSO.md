---
near_miss: "NM-0429"
symbol: "CALYPSO"
contract: "0xF2F3fB78E855D88Ca08b32A16C5D58a6eF9170Ab"
detected_at: "2026-12-11T15:42:32-05:00"
failed_check: "F3"
failed_detail: "liq $16,870 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3130
margin_diff_pct: -15.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 120.612
max_drawdown_pct: 0.0
chg_30m_pct: 120.612
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 58.896
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0429 CALYPSO

Coin: [[CALYPSO-f2f370ab]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,870 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +286% (need +50..+300), 1h +286% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,870 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 50/14=3.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 120.612%, max drawdown 0.0%, 30m change 120.612%, first touch TP, hypothetical exit TP 58.896% → WIN
