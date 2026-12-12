---
near_miss: "NM-0212"
symbol: "DSUP"
contract: "0x7f3B533A644683D93A35028f315891ef3B9c2B4E"
detected_at: "2026-12-07T17:22:48-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.29 (need >=0.82)"
margin_diff: -0.527
margin_diff_pct: -64.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.72
max_drawdown_pct: -55.435
chg_30m_pct: -55.435
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.478
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0212 DSUP

Coin: [[DSUP-7f3b2b4e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.29 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +104% (need +50..+300), 1h +104% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.29 (need >=0.82)
- [[Rule F3]] PASS: liq $28,841 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/9=6.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 59.72%, max drawdown -55.435%, 30m change -55.435%, first touch TP, hypothetical exit TP 25.478% → WIN
