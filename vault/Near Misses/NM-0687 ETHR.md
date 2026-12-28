---
near_miss: "NM-0687"
symbol: "ETHR"
contract: "0x18bCBfC4bE41681F4881CcBd25a478594c1A2253"
detected_at: "2026-12-14T02:19:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 188/124=1.52 (need >=2)"
margin_diff: -0.484
margin_diff_pct: -24.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.359
max_drawdown_pct: -11.651
chg_30m_pct: -2.984
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.966
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0687 ETHR

Coin: [[ETHR-18bc2253]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 188/124=1.52 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.45% (need +50..+300), 1h +283% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.52 (need >=0.82)
- [[Rule F3]] PASS: liq $30,970 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 188/124=1.52 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 44.359%, max drawdown -11.651%, 30m change -2.984%, first touch SL, hypothetical exit BREAKEVEN -1.966% → LOSS
