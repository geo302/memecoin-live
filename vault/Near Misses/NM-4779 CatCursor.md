---
near_miss: "NM-4779"
symbol: "CatCursor"
contract: "0xe51c76A39EFd0E5a8B5a1E76e7D82Fc6950e69e4"
detected_at: "2026-12-25T16:44:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/62=1.35 (need >=2)"
margin_diff: -0.645
margin_diff_pct: -32.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.831
max_drawdown_pct: 0.0
chg_30m_pct: 2.831
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.795
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4779 CatCursor

Coin: [[CatCursor-e51c69e4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/62=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +272% (need +50..+300), 1h +272% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $46,112 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/62=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 2.831%, max drawdown 0.0%, 30m change 2.831%, first touch neither, hypothetical exit F6_TIME 0.795% → WIN
