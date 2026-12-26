---
near_miss: "NM-4616"
symbol: "HELP"
contract: "0x47928B5F57Ee1008Bee2d7Ac43B23F0EEBb17a43"
detected_at: "2026-12-25T05:35:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/61=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.88
max_drawdown_pct: 0.0
chg_30m_pct: 17.799
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.387
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4616 HELP

Coin: [[HELP-47927a43]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/61=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $44,307 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/61=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 25.88%, max drawdown 0.0%, 30m change 17.799%, first touch TP, hypothetical exit TP 23.387% → WIN
