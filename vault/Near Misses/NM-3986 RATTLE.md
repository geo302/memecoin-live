---
near_miss: "NM-3986"
symbol: "RATTLE"
contract: "0xb20000000000000000000055B4b8C6bc195EBA24"
detected_at: "2026-12-23T17:14:37-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.32 (need >=0.82)"
margin_diff: -0.505
margin_diff_pct: -61.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.536
max_drawdown_pct: -0.287
chg_30m_pct: 35.345
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.262
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3986 RATTLE

Coin: [[RATTLE-b200ba24]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.32 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.32 (need >=0.82)
- [[Rule F3]] PASS: liq $82,513 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 39/3=13.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.536%, max drawdown -0.287%, 30m change 35.345%, first touch TP, hypothetical exit BREAKEVEN -2.262% → LOSS
