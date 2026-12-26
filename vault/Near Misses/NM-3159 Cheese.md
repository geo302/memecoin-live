---
near_miss: "NM-3159"
symbol: "Cheese"
contract: "0xe223E1Ea7947cfB93Fb9429B82412eC7791cAbDd"
detected_at: "2026-12-21T13:07:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/57=1.07 (need >=2)"
margin_diff: -0.93
margin_diff_pct: -46.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.282
max_drawdown_pct: 0.0
chg_30m_pct: 10.282
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.098
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3159 Cheese

Coin: [[Cheese-e223abdd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/57=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +106% (need +50..+300), 1h +106% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $32,775 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/57=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.282%, max drawdown 0.0%, 30m change 10.282%, first touch neither, hypothetical exit F6_TIME 8.098% → WIN
