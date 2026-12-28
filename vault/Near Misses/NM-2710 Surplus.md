---
near_miss: "NM-2710"
symbol: "Surplus"
contract: "0xb200000000000000000000f4728130c8f952cA01"
detected_at: "2026-12-20T09:40:03-05:00"
failed_check: "F1"
failed_detail: "5m +365% (need +50..+300), 1h +365% (need <= +3500)"
margin_diff: 65.0
margin_diff_pct: 21.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 74.061
max_drawdown_pct: -18.286
chg_30m_pct: 26.948
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -4.488
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-2710 Surplus

Coin: [[Surplus-b200ca01]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +365% (need +50..+300), 1h +365% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +365% (need +50..+300), 1h +365% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $30,509 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 47/22=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 74.061%, max drawdown -18.286%, 30m change 26.948%, first touch TP, hypothetical exit BREAKEVEN -4.488% → LOSS
