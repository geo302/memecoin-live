---
near_miss: "NM-0426"
symbol: "NLZ"
contract: "0xb200000000000000000000a488Af99e4BD26c1b4"
detected_at: "2026-12-11T14:22:58-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.42
margin_diff_pct: -51.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 101.154
max_drawdown_pct: -1.269
chg_30m_pct: 58.442
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.226
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0426 NLZ

Coin: [[NLZ-b200c1b4]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $40,354 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 33/8=4.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 101.154%, max drawdown -1.269%, 30m change 58.442%, first touch TP, hypothetical exit TP 19.226% → WIN
