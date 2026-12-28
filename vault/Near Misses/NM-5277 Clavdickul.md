---
near_miss: "NM-5277"
symbol: "Clavdickul"
contract: "0xDD75FC9Ad375ef6900153a7043fa0F5643277C5e"
detected_at: "2026-12-26T19:46:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 169/95=1.78 (need >=2)"
margin_diff: -0.221
margin_diff_pct: -11.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5277 Clavdickul

Coin: [[Clavdickul-dd757c5e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 169/95=1.78 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +248% (need +50..+300), 1h +248% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.40 (need >=0.82)
- [[Rule F3]] PASS: liq $46,518 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 169/95=1.78 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
