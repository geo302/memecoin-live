---
near_miss: "NM-1527"
symbol: "KATAKANA"
contract: "0x335e6CD1cC97DFF8a202788Fca5E7E80374c4D0b"
detected_at: "2026-12-17T16:50:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/76=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.385
max_drawdown_pct: 0.0
chg_30m_pct: 15.385
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.1
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1527 KATAKANA

Coin: [[KATAKANA-335e4d0b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/76=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $36,788 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/76=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.385%, max drawdown 0.0%, 30m change 15.385%, first touch neither, hypothetical exit TIME_30M 13.1% → WIN
