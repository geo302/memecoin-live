---
near_miss: "NM-5427"
symbol: "RUSHPAD"
contract: "0x168Cb3Da42f4a5a56f6a9Dc17aC5185923e5C44B"
detected_at: "2026-12-27T18:10:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/81=1.16 (need >=2)"
margin_diff: -0.84
margin_diff_pct: -42.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7515949.383
max_drawdown_pct: -3.605
chg_30m_pct: 7515949.383
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 7367116.722
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5427 RUSHPAD

Coin: [[RUSHPAD-168cc44b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/81=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $43,805 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/81=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7515949.383%, max drawdown -3.605%, 30m change 7515949.383%, first touch TP, hypothetical exit TP 7367116.722% → WIN
