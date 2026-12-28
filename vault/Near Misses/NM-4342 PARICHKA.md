---
near_miss: "NM-4342"
symbol: "PARICHKA"
contract: "0x17B5d4bbDd06B66B35BF67790dBD944f0863FFA7"
detected_at: "2026-12-24T13:43:28-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.68 (need >=0.82)"
margin_diff: -0.14
margin_diff_pct: -17.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 412.229
max_drawdown_pct: 0.0
chg_30m_pct: 400.0
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.769
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4342 PARICHKA

Coin: [[PARICHKA-17b5ffa7]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.68 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +258% (need +50..+300), 1h +258% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.68 (need >=0.82)
- [[Rule F3]] PASS: liq $27,992 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/10=2.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 412.229%, max drawdown 0.0%, 30m change 400.0%, first touch TP, hypothetical exit TP 27.769% → WIN
