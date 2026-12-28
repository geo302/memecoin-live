---
near_miss: "NM-5032"
symbol: "unpaid"
contract: "0x23255c663855c383ADF5c09f78cE7A3bA2bE0688"
detected_at: "2026-12-26T06:10:47-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.70 (need >=0.82)"
margin_diff: -0.124
margin_diff_pct: -15.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1042.373
max_drawdown_pct: 0.0
chg_30m_pct: 936.055
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.444
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5032 unpaid

Coin: [[unpaid-23250688]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.70 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.70 (need >=0.82)
- [[Rule F3]] PASS: liq $27,961 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/9=4.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 1042.373%, max drawdown 0.0%, 30m change 936.055%, first touch TP, hypothetical exit TP 26.444% → WIN
