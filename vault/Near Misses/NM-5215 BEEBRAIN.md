---
near_miss: "NM-5215"
symbol: "BEEBRAIN"
contract: "0x39184666C415B679fe9007F64C66f8070Dc59023"
detected_at: "2026-12-26T15:59:18-05:00"
failed_check: "F3"
failed_detail: "liq $18,704 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -1296
margin_diff_pct: -6.48
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 84.22
max_drawdown_pct: 0.0
chg_30m_pct: 83.315
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 80.572
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5215 BEEBRAIN

Coin: [[BEEBRAIN-39189023]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $18,704 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] FAIL: liq $18,704 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 56/19=2.95 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 84.22%, max drawdown 0.0%, 30m change 83.315%, first touch TP, hypothetical exit TP 80.572% → WIN
