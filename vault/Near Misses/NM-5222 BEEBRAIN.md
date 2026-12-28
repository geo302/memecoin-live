---
near_miss: "NM-5222"
symbol: "BEEBRAIN"
contract: "0xd29d561181233bF050878481292a4Aa45c743c10"
detected_at: "2026-12-26T16:19:14-05:00"
failed_check: "F3"
failed_detail: "liq $19,230 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -770
margin_diff_pct: -3.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.268
max_drawdown_pct: 0.0
chg_30m_pct: 35.268
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.734
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5222 BEEBRAIN

Coin: [[BEEBRAIN-d29d3c10]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,230 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +248% (need +50..+300), 1h +248% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.57 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,230 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 91/40=2.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.268%, max drawdown 0.0%, 30m change 35.268%, first touch TP, hypothetical exit TP 24.734% → WIN
