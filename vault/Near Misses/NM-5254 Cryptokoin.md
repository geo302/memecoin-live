---
near_miss: "NM-5254"
symbol: "Cryptokoin"
contract: "0xd22787ABa92Ff940FA7E4ad9F629283F15774f3e"
detected_at: "2026-12-26T18:49:07-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.222
margin_diff_pct: -27.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.962
max_drawdown_pct: 0.0
chg_30m_pct: 52.312
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.295
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5254 Cryptokoin

Coin: [[Cryptokoin-d2274f3e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $36,263 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/32=2.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 52.962%, max drawdown 0.0%, 30m change 52.312%, first touch TP, hypothetical exit TP 24.295% → WIN
