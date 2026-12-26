---
near_miss: "NM-3149"
symbol: "QDA"
contract: "0xb20000000000000000000007A85797fB4D729D61"
detected_at: "2026-12-21T12:30:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 593/356=1.67 (need >=2)"
margin_diff: -0.334
margin_diff_pct: -16.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -29.518
chg_30m_pct: -29.518
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.715
hypothetical_outcome: "LOSS"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3149 QDA

Coin: [[QDA-b2009d61]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 593/356=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +59.88% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.26 (need >=0.82)
- [[Rule F3]] PASS: liq $43,435 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 593/356=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -29.518%, 30m change -29.518%, first touch SL, hypothetical exit STOP -15.715% → LOSS
