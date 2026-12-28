---
near_miss: "NM-5286"
symbol: "EVEREST"
contract: "0x194a6b2047Ccbd22c146D480EBCD179d9C3A9613"
detected_at: "2026-12-26T20:09:30-05:00"
failed_check: "F1"
failed_detail: "5m +420% (need +50..+300), 1h +420% (need <= +3500)"
margin_diff: 120.0
margin_diff_pct: 40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.897
max_drawdown_pct: 0.0
chg_30m_pct: 1.897
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.121
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5286 EVEREST

Coin: [[EVEREST-194a9613]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +420% (need +50..+300), 1h +420% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +420% (need +50..+300), 1h +420% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.33 (need >=0.82)
- [[Rule F3]] PASS: liq $23,390 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 97/46=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 1.897%, max drawdown 0.0%, 30m change 1.897%, first touch neither, hypothetical exit F6_TIME -0.121% → LOSS
