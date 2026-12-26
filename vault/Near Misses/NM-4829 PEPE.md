---
near_miss: "NM-4829"
symbol: "PEPE++"
contract: "0xdDb10f1f341bbF05860de5D8E34df4174a4E83d9"
detected_at: "2026-12-25T19:37:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/53=1.34 (need >=2)"
margin_diff: -0.66
margin_diff_pct: -33.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.257
max_drawdown_pct: 0.0
chg_30m_pct: 17.257
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.935
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4829 PEPE

Coin: [[PEPE-ddb183d9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/53=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,887 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/53=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.257%, max drawdown 0.0%, 30m change 17.257%, first touch neither, hypothetical exit TIME_30M 14.935% → WIN
