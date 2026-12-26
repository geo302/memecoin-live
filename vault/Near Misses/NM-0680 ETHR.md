---
near_miss: "NM-0680"
symbol: "ETHR"
contract: "0x18bCBfC4bE41681F4881CcBd25a478594c1A2253"
detected_at: "2026-12-14T01:33:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 113/68=1.66 (need >=2)"
margin_diff: -0.338
margin_diff_pct: -16.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.494
max_drawdown_pct: -15.574
chg_30m_pct: -1.178
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.924
hypothetical_outcome: "LOSS"
smart_wallet_count: 54
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0680 ETHR

Coin: [[ETHR-18bc2253]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 113/68=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +85.07% (need +50..+300), 1h +1616% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.51 (need >=0.82)
- [[Rule F3]] PASS: liq $32,509 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 113/68=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 47.494%, max drawdown -15.574%, 30m change -1.178%, first touch SL, hypothetical exit STOP -15.924% → LOSS
