---
near_miss: "NM-2049"
symbol: "Santa"
contract: "0x0F75f1199C685005bD16415c2c984b1423E04648"
detected_at: "2026-12-19T00:20:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/59=1.22 (need >=2)"
margin_diff: -0.78
margin_diff_pct: -39.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.846
max_drawdown_pct: -12.644
chg_30m_pct: 14.763
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.374
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2049 Santa

Coin: [[Santa-0f754648]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/59=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,182 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/59=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.846%, max drawdown -12.644%, 30m change 14.763%, first touch SL, hypothetical exit STOP -14.374% → LOSS
