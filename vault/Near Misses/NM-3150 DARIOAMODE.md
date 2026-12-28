---
near_miss: "NM-3150"
symbol: "DARIOAMODE"
contract: "0x48Edde2B1894DA2C369ef36160E6a44D38617279"
detected_at: "2026-12-21T12:33:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/55=1.35 (need >=2)"
margin_diff: -0.655
margin_diff_pct: -32.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.797
max_drawdown_pct: -0.992
chg_30m_pct: 22.345
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.187
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3150 DARIOAMODE

Coin: [[DARIOAMODE-48ed7279]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/55=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $39,064 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/55=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 31.797%, max drawdown -0.992%, 30m change 22.345%, first touch TP, hypothetical exit TP 29.187% → WIN
