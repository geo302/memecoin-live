---
near_miss: "NM-5193"
symbol: "neuron"
contract: "0xfC82F48B2B11091A120c6cdb1938ab5dFa1fEeC7"
detected_at: "2026-12-26T15:13:22-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.56 (need >=0.82)"
margin_diff: -0.261
margin_diff_pct: -31.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.674
max_drawdown_pct: 0.0
chg_30m_pct: 56.462
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.224
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5193 neuron

Coin: [[neuron-fc82eec7]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.56 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.56 (need >=0.82)
- [[Rule F3]] PASS: liq $34,279 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/28=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 57.674%, max drawdown 0.0%, 30m change 56.462%, first touch TP, hypothetical exit TP 32.224% → WIN
