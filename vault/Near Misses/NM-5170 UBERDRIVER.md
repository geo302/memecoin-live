---
near_miss: "NM-5170"
symbol: "UBERDRIVER"
contract: "0x9A228579fa1120DE3123AaD47696931fDB0F76a7"
detected_at: "2026-12-26T14:19:43-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.78 (need >=0.82)"
margin_diff: -0.043
margin_diff_pct: -5.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.902
max_drawdown_pct: -1.087
chg_30m_pct: 6.922
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 4.805
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5170 UBERDRIVER

Coin: [[UBERDRIVER-9a2276a7]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.78 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.78 (need >=0.82)
- [[Rule F3]] PASS: liq $40,989 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 92/42=2.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.902%, max drawdown -1.087%, 30m change 6.922%, first touch neither, hypothetical exit TIME_30M 4.805% → WIN
