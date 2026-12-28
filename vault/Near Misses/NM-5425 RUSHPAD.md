---
near_miss: "NM-5425"
symbol: "RUSHPAD"
contract: "0x6C2E66C02065203680554c4591Dd53506E1BEF40"
detected_at: "2026-12-27T18:00:45-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.33 (need >=0.82)"
margin_diff: -0.486
margin_diff_pct: -59.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 69.985
max_drawdown_pct: 0.0
chg_30m_pct: 69.985
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.861
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5425 RUSHPAD

Coin: [[RUSHPAD-6c2eef40]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.33 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +117% (need +50..+300), 1h +117% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.33 (need >=0.82)
- [[Rule F3]] PASS: liq $35,178 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 40/13=3.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 69.985%, max drawdown 0.0%, 30m change 69.985%, first touch TP, hypothetical exit TP 20.861% → WIN
