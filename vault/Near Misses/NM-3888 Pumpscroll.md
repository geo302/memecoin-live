---
near_miss: "NM-3888"
symbol: "Pumpscroll"
contract: "0xEC4C389A0AF7dbDEfb15AFa8eab9Ad5C1D91bedf"
detected_at: "2026-12-23T10:39:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/65=1.11 (need >=2)"
margin_diff: -0.892
margin_diff_pct: -44.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.346
max_drawdown_pct: 0.0
chg_30m_pct: 23.346
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.903
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3888 Pumpscroll

Coin: [[Pumpscroll-ec4cbedf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/65=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $38,252 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/65=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 23.346%, max drawdown 0.0%, 30m change 23.346%, first touch TP, hypothetical exit TP 20.903% → WIN
