---
near_miss: "NM-4142"
symbol: "Christmas"
contract: "0x4Ed007C2c8F4a1E0573EF96A74F7796aCc0f796D"
detected_at: "2026-12-24T02:29:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/52=1.17 (need >=2)"
margin_diff: -0.827
margin_diff_pct: -41.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.564
max_drawdown_pct: 0.0
chg_30m_pct: 35.564
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.071
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4142 Christmas

Coin: [[Christmas-4ed0796d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/52=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $38,257 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/52=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.564%, max drawdown 0.0%, 30m change 35.564%, first touch TP, hypothetical exit TP 25.071% → WIN
