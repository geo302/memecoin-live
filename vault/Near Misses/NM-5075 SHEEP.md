---
near_miss: "NM-5075"
symbol: "SHEEP"
contract: "0x02Db92904B589C08C9a1C20784d77a9Ae29F297D"
detected_at: "2026-12-26T08:47:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/64=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.547
max_drawdown_pct: 0.0
chg_30m_pct: 17.547
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.22
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5075 SHEEP

Coin: [[SHEEP-02db297d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/64=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $37,404 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/64=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.547%, max drawdown 0.0%, 30m change 17.547%, first touch neither, hypothetical exit TIME_30M 15.22% → WIN
