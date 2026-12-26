---
near_miss: "NM-4029"
symbol: "ATLAS"
contract: "0xb200000000000000000000f1442b8BFaEDCDa52E"
detected_at: "2026-12-23T20:06:24-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.2
margin_diff_pct: -24.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.26
max_drawdown_pct: -4.921
chg_30m_pct: -4.921
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -6.803
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4029 ATLAS

Coin: [[ATLAS-b200a52e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +89.08% (need +50..+300), 1h +766% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $74,627 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 108/42=2.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.26%, max drawdown -4.921%, 30m change -4.921%, first touch neither, hypothetical exit BREAKEVEN -6.803% → LOSS
