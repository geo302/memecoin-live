---
near_miss: "NM-3487"
symbol: "FABLET"
contract: "0xB200000000000000000000eF242496256731a57c"
detected_at: "2026-12-22T08:58:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.66 (need >=0.82)"
margin_diff: -0.162
margin_diff_pct: -19.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.883
max_drawdown_pct: -12.183
chg_30m_pct: -0.444
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.104
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3487 FABLET

Coin: [[FABLET-b200a57c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.66 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +52.01% (need +50..+300), 1h +974% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.66 (need >=0.82)
- [[Rule F3]] PASS: liq $81,498 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 117/54=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 33.883%, max drawdown -12.183%, 30m change -0.444%, first touch TP, hypothetical exit TP 19.104% → WIN
