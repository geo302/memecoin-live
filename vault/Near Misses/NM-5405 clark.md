---
near_miss: "NM-5405"
symbol: "clark"
contract: "0xA90fbE7E921464Dd15dAd7771CC2A8e9e376DDdF"
detected_at: "2026-12-27T10:57:16-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.189
margin_diff_pct: -23.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.673
max_drawdown_pct: -3.576
chg_30m_pct: 11.673
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.462
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5405 clark

Coin: [[clark-a90fdddf]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $37,758 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 67/29=2.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 11.673%, max drawdown -3.576%, 30m change 11.673%, first touch neither, hypothetical exit TIME_30M 9.462% → WIN
