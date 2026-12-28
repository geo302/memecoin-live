---
near_miss: "NM-5108"
symbol: "Happyfeet"
contract: "0xD0a18025b36F5B4eC36796c0d9B6Ea6B15008fa5"
detected_at: "2026-12-26T11:01:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/55=1.53 (need >=2)"
margin_diff: -0.473
margin_diff_pct: -23.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.499
max_drawdown_pct: 0.0
chg_30m_pct: 21.499
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.093
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5108 Happyfeet

Coin: [[Happyfeet-d0a18fa5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/55=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $40,372 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/55=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 21.499%, max drawdown 0.0%, 30m change 21.499%, first touch TP, hypothetical exit TP 19.093% → WIN
