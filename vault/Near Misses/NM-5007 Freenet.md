---
near_miss: "NM-5007"
symbol: "Freenet"
contract: "0xA5A75C86cac7f95731705B61626c105a94CE92F5"
detected_at: "2026-12-26T04:47:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/66=1.38 (need >=2)"
margin_diff: -0.621
margin_diff_pct: -31.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.697
chg_30m_pct: -3.697
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.604
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5007 Freenet

Coin: [[Freenet-a5a792f5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/66=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +259% (need +50..+300), 1h +259% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $44,561 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/66=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.697%, 30m change -3.697%, first touch neither, hypothetical exit F6_TIME -5.604% → LOSS
