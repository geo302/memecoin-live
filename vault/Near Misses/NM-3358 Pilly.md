---
near_miss: "NM-3358"
symbol: "Pilly"
contract: "0xb35E8b91fA704443df316Aa3E0f2E8e5BD6b690f"
detected_at: "2026-12-22T01:55:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/57=1.26 (need >=2)"
margin_diff: -0.737
margin_diff_pct: -36.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.953
max_drawdown_pct: 0.0
chg_30m_pct: 14.33
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.518
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3358 Pilly

Coin: [[Pilly-b35e690f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/57=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,520 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/57=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.953%, max drawdown 0.0%, 30m change 14.33%, first touch TP, hypothetical exit TP 20.518% → WIN
