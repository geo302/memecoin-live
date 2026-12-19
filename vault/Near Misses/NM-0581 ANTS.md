---
near_miss: "NM-0581"
symbol: "ANTS"
contract: "0x0E93E8bEF7b06439CB58049a49619a067C98fF4f"
detected_at: "2026-12-13T04:28:44-05:00"
failed_check: "F1"
failed_detail: "5m +665% (need +50..+300), 1h +665% (need <= +3500)"
margin_diff: 365.0
margin_diff_pct: 121.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 126.084
max_drawdown_pct: -38.266
chg_30m_pct: 93.811
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -39.489
hypothetical_outcome: "LOSS"
smart_wallet_count: 14
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0581 ANTS

Coin: [[ANTS-0e93ff4f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +665% (need +50..+300), 1h +665% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +665% (need +50..+300), 1h +665% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $30,463 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 45/13=3.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 126.084%, max drawdown -38.266%, 30m change 93.811%, first touch SL, hypothetical exit BREAKEVEN -39.489% → LOSS
