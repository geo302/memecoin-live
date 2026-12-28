---
near_miss: "NM-5218"
symbol: "BEEBRAIN"
contract: "0xc412EcCC28Db79d62338d71e65481271824d5Ec4"
detected_at: "2026-12-26T16:04:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.211
margin_diff_pct: -25.73
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 70.724
max_drawdown_pct: 0.0
chg_30m_pct: 60.418
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.281
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5218 BEEBRAIN

Coin: [[BEEBRAIN-c4125ec4]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $35,635 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/32=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 70.724%, max drawdown 0.0%, 30m change 60.418%, first touch TP, hypothetical exit TP 35.281% → WIN
