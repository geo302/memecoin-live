---
near_miss: "NM-3599"
symbol: "Bcash"
contract: "0xb200000000000000000000606FFa828181838869"
detected_at: "2026-12-22T16:57:05-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.38 (need >=0.82)"
margin_diff: -0.438
margin_diff_pct: -53.41
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 375.806
max_drawdown_pct: -41.835
chg_30m_pct: 351.613
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -42.986
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3599 Bcash

Coin: [[Bcash-b2008869]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.38 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.38 (need >=0.82)
- [[Rule F3]] PASS: liq $25,602 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 46/18=2.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 375.806%, max drawdown -41.835%, 30m change 351.613%, first touch SL, hypothetical exit STOP -42.986% → LOSS
