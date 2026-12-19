---
near_miss: "NM-0149"
symbol: "Blep"
contract: "0xED1228Ee35E197dB9EDEBd6f09966041656651aa"
detected_at: "2026-12-05T13:40:42-05:00"
failed_check: "F3"
failed_detail: "liq $19,480 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -10520
margin_diff_pct: -35.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 94.802
max_drawdown_pct: -10.923
chg_30m_pct: 52.262
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -12.687
hypothetical_outcome: "LOSS"
smart_wallet_count: 5
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0149 Blep

Coin: [[Blep-ed1251aa]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,480 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +62.31% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 6.91 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,480 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 314/157=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 94.802%, max drawdown -10.923%, 30m change 52.262%, first touch SL, hypothetical exit BREAKEVEN -12.687% → LOSS
